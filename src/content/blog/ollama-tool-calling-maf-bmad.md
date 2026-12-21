---
title: 'Tool Calling Local com Ollama (Gemma 4 12B) + Microsoft Agent Framework + BMAD v7 em C#'
description: 'Como evoluir um grafo multi-agente em .NET 10 para rodar 100% local e gratuito no Ollama com Tool Calling, sandbox por papel e auditoria real pelo QA.'
pubDate: 'Dec 20 2026'
---

No [primeiro artigo](/blog/microsoft-agent-framework-bmad-acp/), montamos um time multi-agente em **C# (.NET 10)** unindo **Microsoft Agent Framework + BMAD-METHOD v7 + ACP (`agy acp`)**.

Mas fica uma pergunta natural: **e se eu quiser rodar esse mesmo grafo 100% local, offline e sem custo de API — usando o Ollama?**

Neste guia prático, vamos evoluir a arquitetura para rodar com **`gemma4:12b`** (ou **`qwen3.6`**) no Ollama, adicionando **Tool Calling com política de permissões por papel** e **sandbox em disco** para que os Devs criem arquivos reais e o QA inspecione o código de verdade.

---

## 1. Primeiro, uma dúvida clássica: se o modelo já suporta Tool Calling, por que preciso de C#?

Essa é uma das confusões mais comuns ao começar com agentes locais:

> **O modelo (LLM) nunca executa nada no seu computador — ele só *pede* para executar.**

Quando um modelo como `gemma4:12b` ou `qwen3.6` suporta `tools`, significa que ele sabe responder um JSON estruturado em vez de texto comum:

```json
{
  "tool_calls": [
    {
      "function": {
        "name": "write_file",
        "arguments": {
          "relativePath": "backend/HealthEndpoint.cs",
          "content": "using Microsoft.AspNetCore.Mvc; ..."
        }
      }
    }
  ]
}
```

O processo sempre tem **dois lados**:

- **O modelo no Ollama = o cérebro:** decide *qual* ferramenta chamar e gera o conteúdo/parâmetros.
- **O seu código C# = as mãos + o segurança:** recebe o pedido, valida se aquele papel tem permissão, trava o caminho dentro do sandbox, grava o arquivo (ou roda `dotnet test`) e devolve o resultado para o modelo continuar raciocinando.

No **ACP (`agy acp`)**, o Antigravity CLI já traz cérebro + mãos embutidos. No **Ollama puro**, o Ollama entrega só o cérebro — e o nosso C# fornece as mãos com controle total de segurança.

---

## 2. Verificando quais modelos locais suportam `tools`

Antes de escolher o modelo, você pode consultar o endpoint `/api/show` do próprio Ollama no PowerShell para confirmar as *capabilities* de cada modelo instalado:

```powershell
foreach ($m in @("gemma4:12b","qwen3.6:latest","phi3.5:latest","llama3.2:1b")) {
  $r = Invoke-RestMethod -Method Post -Uri "http://localhost:11434/api/show" `
       -ContentType "application/json" -Body (@{ name = $m } | ConvertTo-Json)
  Write-Host "$m => $($r.capabilities -join ', ')"
}
```

Resultado real na máquina local:

| Modelo no Ollama | Suporte a `tools`? | Capabilities |
| :--- | :---: | :--- |
| **`gemma4:12b`** | **Sim** | `completion, vision, audio, tools, thinking` |
| **`qwen3.6:latest`** | **Sim** | `completion, vision, tools, thinking` |
| `llama3.2:1b` | Sim *(muito pequeno para código complexo)* | `completion, tools` |
| `phi3.5:latest` | Não | `completion` |

---

## 3. Desacoplando o motor com `IAgentRunner`

Para alternar entre **ACP (`agy acp`)**, **Ollama local (`--ollama gemma4:12b`)** e **Mock (`--mock`)** sem tocar em nenhum nó do grafo do **Microsoft Agent Framework**, extraímos uma interface simples:

```csharp
public interface IAgentRunner : IAsyncDisposable
{
    Task InitializeAsync(CancellationToken ct = default);
    Task<string> RunRolePromptAsync(
        string roleName,
        string prompt,
        string workingDirectory,
        bool jsonMode = false,
        CancellationToken ct = default);
}
```

Assim, todos os executores (`PmExecutor`, `ProductOwnerExecutor`, `DevTeamExecutor`, `QaExecutor`) recebem `IAgentRunner` por injeção — o grafo do `WorkflowBuilder` continua idêntico!

---

## 4. Política de Ferramentas por Papel + Sandbox (`generated-app/`)

Em vez de liberar escrita e terminal para todos os agentes, aplicamos o **princípio do menor privilégio** em `OllamaAgentRunner.cs`:

| Papel BMAD v7 | Ferramentas liberadas | Motivo |
| :--- | :--- | :--- |
| **`bmad-agent-pm` (John)** | Nenhuma (`format: "json"`) | Foca em elicitation e geração de `prd.md`, sem risco de tocar no código. |
| **`bmad-agent-po` (Sofia)** | Nenhuma | Fatia `prd.md` em stories (`tickets/epic-01/*.md`). |
| **`bmad-agent-dev` (Amelia)** | `list_files`, `read_file`, **`write_file`** | Cria código real em `generated-app/` (bloqueado fora do sandbox). |
| **`bmad-review` + QA** | `list_files`, `read_file`, **`run_dotnet`** (`build`/`test`) | Inspeciona os arquivos reais criados e pode rodar build/testes sem poder editar código. |

### Proteção contra Path Traversal no C#

Qualquer tentativa de sair do diretório `generated-app/` (como `../../Program.cs`) é bloqueada antes de encostar no disco:

```csharp
private static string ResolveSafePath(string sandboxDir, string relativePath)
{
    var rootFull = Path.GetFullPath(sandboxDir);
    var combined = Path.GetFullPath(Path.Combine(rootFull, relativePath.TrimStart('/', '\\')));
    if (!combined.StartsWith(rootFull, StringComparison.OrdinalIgnoreCase))
        throw new UnauthorizedAccessException("Acesso fora do sandbox generated-app/ bloqueado.");

    return combined;
}
```

---

## 5. O Loop de Tool Calling no `OllamaAgentRunner.cs`

A cada chamada ao `/api/chat` do Ollama, verificamos se `message.tool_calls` veio preenchido. Se veio, executamos cada ferramenta em C#, devolvemos uma mensagem `role: "tool"` no histórico e repetimos até o modelo dar a resposta final (com limite `maxToolSteps = 6`):

```csharp
for (var step = 1; step <= maxToolSteps; step++)
{
    var body = new JsonObject
    {
        ["model"] = _model,
        ["stream"] = false,
        ["messages"] = messages.DeepClone()
    };

    if (tools.Count > 0)
        body["tools"] = tools.DeepClone();
    else if (jsonMode)
        body["format"] = "json";

    // POST http://localhost:11434/api/chat ...
    messages.Add(assistantMsg.DeepClone());

    var toolCalls = assistantMsg["tool_calls"] as JsonArray;
    if (toolCalls is null || toolCalls.Count == 0)
        return assistantMsg["content"]?.GetValue<string>()?.Trim() ?? "";

    foreach (var tc in toolCalls.OfType<JsonObject>())
    {
        var toolName = tc["function"]!["name"]!.GetValue<string>();
        var argsObj = tc["function"]!["arguments"] as JsonObject ?? new JsonObject();

        var result = await ExecuteToolAsync(roleName, toolName, argsObj, sandboxDir, ct);
        messages.Add(new JsonObject
        {
            ["role"] = "tool",
            ["tool_name"] = toolName,
            ["content"] = result
        });
    }
}
```

> **Duas lições aprendidas nos testes reais:**
> 1. **Não misture `format: "json"` com `tools` na mesma chamada:** em vários modelos no Ollama, forçar `format: "json"` junto com `tools` atrapalha a emissão de `tool_calls`. Use `format: "json"` apenas quando `tools.Count == 0`.
> 2. **Limpe o prompt do `SKILL.md` do BMAD para LLMs sem shell:** skills oficiais do BMAD v7 trazem comandos `uv run ... render_skill.py` no corpo. Para o Ollama, extraia apenas o `name` e `description` do frontmatter — caso contrário modelos menores tentam explicar como rodar `uv run` em vez de executar a tarefa.

---

## 6. Resultado Real Rodando com `gemma4:12b`

Executando o comando abaixo no PowerShell (100% local, sem internet e sem API key):

```powershell
dotnet run -- --ollama gemma4:12b --auto-answer "Criar endpoint de healthcheck GET /health retornando 200 OK com status e timestamp"
```

O log real da execução mostrou cada papel exercendo exatamente suas ferramentas:

```text
=== [bmad-agent-pm | John] Elicitation & PRD (Rodada 1 -> 2) ===
  -> Levantou 4 duvidas (formato de status, ISO 8601, dependencias, erro 503)
  -> Gerou _bmad-output/initiative-task-manager/prd.md

=== [bmad-agent-po | Sofia] Fatiando Story 1.1 ===
  -> Gerou _bmad-output/initiative-task-manager/tickets/epic-01/1.1-story.md

=== [bmad-agent-dev | Amelia] DevBackend + DevFrontend em PARALELO ===
  [Tool:DevBackend]  -> write_file({"relativePath":"backend/HealthEndpoint.cs", ...})
  [Tool:DevFrontend] -> list_files({})
  [Tool:DevFrontend] -> write_file({"relativePath":"frontend/healthService.js", ...})

=== [bmad-review + bmad-qa-generate-e2e-tests] Quality Gate ===
  [Tool:QA] -> list_files({})
  [Tool:QA] -> read_file({"relativePath":"backend/HealthEndpoint.cs"})
  [Tool:QA] -> read_file({"relativePath":"frontend/healthService.js"})
  [BMAD Quality Gate] PASS -> seguindo para Release!
```

Os arquivos reais `generated-app/backend/HealthEndpoint.cs` e `generated-app/frontend/healthService.js` foram gravados no disco pelo C# a partir das chamadas do `gemma4:12b`, e o **QA abriu e auditou ambos os arquivos** antes de aprovar a sprint.

---

## 7. Prós e Contras: Ollama + Tool Calling vs ACP (`agy acp`)

| Prós (Ollama + Tool Calling em C#) | Contras |
| :--- | :--- |
| **100% local, privado e sem custo:** roda offline, sem API key e sem limite de cota por requisição. | **Hardware e latência:** modelos de 12B em máquina local levam vários minutos para concluir um ciclo completo com múltiplos agentes. |
| **Controle total de segurança:** você define exatamente cada ferramenta, sandbox e validação de path em C#. | **Você mantém o ferramental:** diferente do `agy acp` (que já vem com editor, diffs e terminal prontos), no Ollama você implementa (ou pluga via MCP) cada ferramenta. |
| **Modo híbrido fácil:** com `IAgentRunner`, dá para usar Ollama no PM/PO e `agy acp` nos Devs/QA no mesmo grafo. | **Menor capacidade em codebases grandes:** modelos locais de 8B–12B funcionam muito bem em escopos focados, mas ainda ficam atrás de modelos frontier em refatorações multi-arquivo complexas. |

---

### Conclusão

Adicionar **Tool Calling em C# sobre o Ollama** fecha o ciclo completo de uma arquitetura agêntica local: você deixa de depender de APIs pagas para experimentar **Microsoft Agent Framework + BMAD v7**, ganha controle cirúrgico de segurança por papel e entende na prática como todo agente de código moderno funciona por baixo dos panos.

A melhor combinação para o dia a dia continua sendo **escolher o motor certo para cada etapa**: modelos locais no Ollama quando privacidade, custo zero ou triagem rápida importam, e agentes completos via ACP quando a tarefa exige engenharia pesada em repositórios grandes.
