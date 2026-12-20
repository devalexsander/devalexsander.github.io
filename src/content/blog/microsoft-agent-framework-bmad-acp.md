---
title: 'Guia Prático: Microsoft Agent Framework + BMAD-METHOD v7 + ACP em C# (.NET 10)'
description: 'Tutorial passo a passo integrando o BMAD-METHOD v7.2.1 oficial (instalado para Antigravity CLI), grafos determinísticos no Microsoft Agent Framework e execução via ACP em C#.'
pubDate: 'Dec 15 2026'
---

Se você já tentou montar um time de agentes de IA (PM, PO, Dev, QA) colocando todos dentro do mesmo chat, provavelmente viu o que acontece na prática: **os agentes começam a codar antes de entender o requisito, conversam em círculo ou aprovam o próprio código sem validação real**.

Neste tutorial, vamos construir passo a passo uma arquitetura local em **C# (.NET 10)** unindo o **BMAD-METHOD v7 oficial**, o **Microsoft Agent Framework** e o **Agent Client Protocol (ACP)** — separando o problema em **3 camadas claras**.

---

## 1. A Arquitetura em 3 Camadas

| Camada | Tecnologia | Responsabilidade |
| :--- | :--- | :--- |
| **Metodologia & Skills Oficiais** | **BMAD-METHOD v7.2.1** (`.agents/skills/bmad-*` + `_bmad-output/`) | Instala as skills oficiais de agentes ágeis (`bmad-agent-pm`, `bmad-agent-po`, `bmad-agent-dev`, `bmad-review`, `bmad-qa-generate-e2e-tests`) e padroniza a árvore de artefatos (`prd.md`, `tickets/epic-01/*.md`, `qa/`). |
| **Orquestração & Estado** | **Microsoft Agent Framework** (`Microsoft.Agents.AI.Workflows`) | Controla o grafo de execução em C#, arestas condicionais, pausas humanas (*Human-in-the-Loop*) e paralelismo. |
| **Motor de Execução** | **ACP — Agent Client Protocol** (`agy acp`) | Conecta cada nó do grafo ao **Antigravity CLI** via JSON-RPC (`stdio`), que lê nativamente `.agents/skills/` e executa edições/comandos sem precisar de `GEMINI_API_KEY`. |

### Como o fluxo funciona na prática

O grafo possui **dois ciclos de qualidade explícitos**:

```text
Requisito
   │
   ▼
[bmad-agent-pm | John] ──(Tem dúvidas?)──► [Você responde] ──► volta pro [PM]
   │
   ▼ (Sem dúvidas: gera _bmad-output/{initiative}/prd.md)
[Gate Humano: Aprovar PRD?] ──(Pediu ajuste)──► volta pro [PM]
   │
   ▼ (Aprovado)
[bmad-agent-po | Sofia] (fatia _bmad-output/.../tickets/epic-01/1.N-story.md)
   │
   ├──► [bmad-agent-dev | DevBackend]  (sessão ACP 1) ──┐
   └──► [bmad-agent-dev | DevFrontend] (sessão ACP 2) ──┴──► [bmad-review + QA]
                                                                    │
                 ┌───(FAIL e iter < 3)──────────────────────────────┤
                 ▼                                                  ▼ (PASS)
         volta pro [bmad-agent-po]                              [Release]
```

> **Por que isso funciona melhor que um chat livre?**
> Porque o grafo em C# **garante** que nenhum Dev encosta no código enquanto o PM tiver dúvidas ou você não aprovar o `prd.md`, e nenhuma entrega termina sem passar pelo Quality Gate do QA.

---

## 2. Pré-requisitos e Instalação Oficial do BMAD v7

Crie o projeto console em **.NET 10** e instale o pacote de Workflows do **Microsoft Agent Framework**:

```powershell
dotnet new console -n DevTeamMafAcp
cd DevTeamMafAcp
dotnet add package Microsoft.Agents.AI.Workflows --prerelease
```

Agora instale o **BMAD-METHOD v7** diretamente no projeto usando o target oficial para **Antigravity CLI** (`-t antigravity-cli`):

```powershell
npx bmad-method install -m method -t antigravity-cli -y
```

E, para rodar com o **Antigravity real** (autenticado com sua conta Google, sem `GEMINI_API_KEY`), instale a Antigravity CLI:

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
agy acp --login
```

---

## 3. O que o BMAD-METHOD v7.2.1 instala de verdade

Ao rodar o instalador oficial com `-t antigravity-cli`, o BMAD cria `skills-lock.json` e instala as skills oficiais diretamente em `.agents/skills/` — exatamente a pasta que o **Antigravity CLI (`agy acp`)** descobre automaticamente:

```text
DevTeamMafAcp/
├── .agents/
│   └── skills/
│       ├── bmad/                         # Orquestrador e setup do BMAD
│       ├── bmad-agent-pm/                # John — Product Manager (PRD & requisitos)
│       ├── bmad-agent-po/                # Sofia — Product Owner (árvore de tickets & stories)
│       ├── bmad-agent-dev/               # Amelia — Developer (implementação)
│       ├── bmad-agent-architect/         # Architect (arquitetura)
│       ├── bmad-advanced-elicitation/    # Refinamento profundo de requisitos
│       ├── bmad-review/                  # Revisão de qualidade
│       └── bmad-qa-generate-e2e-tests/   # Testes E2E e API
├── _bmad-output/                         # Árvore oficial de artefatos gerados
│   └── initiative-task-manager/
│       ├── prd.md
│       ├── tickets/
│       │   └── epic-01/
│       │       ├── 1.1-story.md
│       │       └── 1.2-story.md
│       └── qa/
│           ├── qa-gate-iter1.json
│           └── qa-gate-iter2.json
└── skills-lock.json
```

> **Nota sobre a evolução do BMAD:** na v7, **Sofia (`bmad-agent-po`)** concentra a árvore de tickets (`program-*` → `initiative-*` → `epic-*` → `story`), enquanto **John (`bmad-agent-pm`)** conduz a visão de produto e o PRD, e **Amelia (`bmad-agent-dev`)** executa as stories.

### Integrando as skills e artefatos oficiais no C# (`BmadWorkspace.cs`)

Nossa classe `BmadWorkspace` verifica se as skills oficiais estão instaladas em `.agents/skills/` e grava todos os artefatos na árvore `_bmad-output/{initiative}/`:

```csharp
public sealed class BmadWorkspace
{
    public string RootDir { get; }
    public string SkillsDir { get; }
    public string InitiativeDir { get; }
    public string TicketsDir { get; }
    public string QaDir { get; }

    public BmadWorkspace(string rootDir, string initiative = "initiative-task-manager")
    {
        RootDir = rootDir;
        SkillsDir = Path.Combine(rootDir, ".agents", "skills");
        InitiativeDir = Path.Combine(rootDir, "_bmad-output", initiative);
        TicketsDir = Path.Combine(InitiativeDir, "tickets", "epic-01");
        QaDir = Path.Combine(InitiativeDir, "qa");

        Directory.CreateDirectory(InitiativeDir);
        Directory.CreateDirectory(TicketsDir);
        Directory.CreateDirectory(QaDir);
    }

    public bool HasOfficialSkill(string skillName) =>
        File.Exists(Path.Combine(SkillsDir, skillName, "SKILL.md"));

    public Task SavePrdAsync(string md, CancellationToken ct = default) =>
        File.WriteAllTextAsync(Path.Combine(InitiativeDir, "prd.md"), md, ct);

    public Task SaveStoryAsync(int iter, string md, CancellationToken ct = default) =>
        File.WriteAllTextAsync(Path.Combine(TicketsDir, $"1.{iter}-story.md"), md, ct);
}
```

---

## 4. Modelando o Estado da Sprint (`SprintState.cs`)

No **Microsoft Agent Framework**, o estado trafega entre os nós (`Executor`) como um `record` imutável e é salvo como checkpoint JSON a cada etapa:

```csharp
public sealed record SprintState
{
    public string SprintId { get; init; } = $"sprint_{DateTimeOffset.UtcNow:yyyyMMdd_HHmmss}";
    public string Requirement { get; init; } = "";
    public int Iteration { get; init; }
    public int MaxIterations { get; init; } = 3;

    // Ciclo 1: Refinamento com John (bmad-agent-pm)
    public int PmRefinementRound { get; init; }
    public bool PmHasQuestions { get; init; }
    public List<string> PmQuestions { get; init; } = [];
    public List<string> RefinementHistory { get; init; } = [];
    public bool PmApprovedByHuman { get; init; }

    // Ciclo 2: Execução e Quality Gate
    public string Prd { get; init; } = "";
    public string TasksJson { get; init; } = "";
    public string BackendOutput { get; init; } = "";
    public string FrontendOutput { get; init; } = "";
    public bool QaApproved { get; init; }
    public string QaReport { get; init; } = "";
}
```

---

## 5. Conectando ao Antigravity via ACP (`AcpClient.cs`)

O **Agent Client Protocol (ACP)** conecta seu orquestrador C# ao `agy acp` via JSON-RPC 2.0 sobre `stdin`/`stdout`. Como o `agy acp` roda no `cwd` do projeto, ele enxerga automaticamente as skills oficiais do BMAD em `.agents/skills/`.

Cada papel abre uma **sessão ACP isolada** (`session/new` → `session/prompt`), evitando contaminação de contexto entre PM, PO, Devs e QA:

```csharp
public async Task<string> RunRolePromptAsync(string roleName, string prompt, string cwd, CancellationToken ct)
{
    var sessionRes = await SendRequestAsync("session/new", new JsonObject
    {
        ["cwd"] = cwd,
        ["mcpServers"] = new JsonArray(),
    }, ct);

    var sessionId = sessionRes!["sessionId"]!.GetValue<string>();
    var buffer = new StringBuilder();
    _sessionBuffers[sessionId] = buffer;

    await SendRequestAsync("session/prompt", new JsonObject
    {
        ["sessionId"] = sessionId,
        ["prompt"] = new JsonArray
        {
            new JsonObject { ["type"] = "text", ["text"] = $"[ROLE:{roleName}]\n{prompt}" }
        }
    }, ct);

    return buffer.ToString().Trim();
}
```

> **Atenção no Windows:** use sempre `StandardInputEncoding = new UTF8Encoding(false)` (UTF-8 **sem BOM**), pois o BOM (`\uFEFF`) quebra parsers JSON-RPC.

---

## 6. Criando os Executors e Rodando Devs em Paralelo

Cada papel do BMAD vira um `Executor<SprintState, SprintState>` que instrui o Antigravity a ativar a skill oficial correspondente (`bmad-agent-pm`, `bmad-agent-po`, `bmad-agent-dev`, `bmad-review` / `bmad-qa-generate-e2e-tests`).

No `DevTeamExecutor`, disparamos `DevBackend` e `DevFrontend` **em paralelo** com `Task.WhenAll`:

```csharp
public sealed class DevTeamExecutor(AcpClient acp, BmadWorkspace bmad)
    : Executor<SprintState, SprintState>("BMAD_Devs")
{
    private readonly string _skillRef = bmad.LoadSkillMetadata("bmad-agent-dev");

    public override async ValueTask<SprintState> HandleAsync(
        SprintState state, IWorkflowContext context, CancellationToken ct = default)
    {
        var backendTask = acp.RunRolePromptAsync(
            "DevBackend",
            $"Ative a skill oficial `bmad-agent-dev` (Amelia).\n{_skillRef}\n\nStory:\n{state.TasksJson}",
            bmad.RootDir, ct);

        var frontendTask = acp.RunRolePromptAsync(
            "DevFrontend",
            $"Ative a skill oficial `bmad-agent-dev` (Amelia).\n{_skillRef}\n\nStory:\n{state.TasksJson}",
            bmad.RootDir, ct);

        await Task.WhenAll(backendTask, frontendTask);

        return state with
        {
            BackendOutput = backendTask.Result,
            FrontendOutput = frontendTask.Result
        };
    }
}
```

---

## 7. Montando o Grafo no `WorkflowBuilder`

No `Program.cs`, conectamos os dois ciclos usando arestas condicionais tipadas do **Microsoft Agent Framework**:

```csharp
var workflow = new WorkflowBuilder(pm)
    .WithName("MAF_BMAD_V7_Workflow")

    // Ciclo 1: Elicitation — John (bmad-agent-pm) só avança quando zera dúvidas
    .AddEdge<SprintState>(pm, humanRefinement, s => s is not null && s.PmHasQuestions)
    .AddEdge(humanRefinement, pm)
    .AddEdge<SprintState>(pm, humanApproval, s => s is not null && !s.PmHasQuestions)
    .AddEdge<SprintState>(humanApproval, pm, s => s is not null && !s.PmApprovedByHuman)
    .AddEdge<SprintState>(humanApproval, po, s => s is not null && s.PmApprovedByHuman)

    // Ciclo 2: Delivery — Sofia (PO) -> Amelia (Devs em paralelo) -> QA Gate
    .AddEdge(po, devTeam)
    .AddEdge(devTeam, qa)
    .AddEdge<SprintState>(qa, po, s => s is not null && !s.QaApproved && s.Iteration < s.MaxIterations)
    .AddEdge<SprintState>(qa, release, s => s is not null && (s.QaApproved || s.Iteration >= s.MaxIterations))
    .WithOutputFrom(release)
    .Build();

await using var run = await InProcessExecution.RunStreamingAsync(workflow, initialState);
```

---

## 8. O que acontece na execução

1. **Verificação automática:** na inicialização, o programa confirma as 4 skills oficiais em `.agents/skills/` (`4/4`).
2. **Rodada 1 (`bmad-agent-pm`):** John detecta ambiguidades de persistência e validação → o grafo pausa e coleta suas respostas no terminal.
3. **Rodada 2 (`bmad-agent-pm`):** sem dúvidas, John grava `_bmad-output/initiative-task-manager/prd.md` e o **Gate Humano** pede sua confirmação.
4. **Iteração 1:** Sofia (`bmad-agent-po`) gera `tickets/epic-01/1.1-story.md`, os Devs executam em paralelo e o QA Gate retorna `FAIL` (`qa/qa-gate-iter1.json`).
5. **Iteração 2 (Loop Automático):** a aresta condicional do Microsoft Agent Framework devolve para Sofia criar `tickets/epic-01/1.2-story.md` (bugfix) → Devs corrigem → QA Gate retorna `PASS` → `Release` encerra a sprint!

---

## 9. Armadilhas reais antes de levar isso para produção

1. **Concorrência de arquivos:** nunca rode dois Devs editando o mesmo diretório ao mesmo tempo — isole cada worker de escrita em sua própria `git worktree`.
2. **Permissões no ACP (`session/request_permission`):** aplique política por papel (ex.: `PM` e `PO` somente leitura; `Dev` restrito à sua worktree; `QA` apenas comandos de teste).
3. **QA precisa rodar testes reais:** um QA que só lê resumo vira enfeite. Dê a ele acesso para rodar `dotnet test`, linters e testes E2E.
4. **Custo de cota e latência:** cada sessão ACP executa um agente completo com vários passos internos. Reserve esse grafo para features médias/grandes ou automações ponta a ponta.

---

## 10. Prós e Contras dessa Arquitetura

Antes de adotar esse desenho no seu dia a dia, vale pesar honestamente o que você ganha e o que você paga de complexidade:

| Prós | Contras |
| :--- | :--- |
| **Controle determinístico real:** o grafo em C# garante que o PRD seja aprovado antes de codar e que o QA sempre valide antes do merge. | **Overhead para tarefas simples:** para um bugfix pequeno, rodar múltiplos agentes é muito mais lento que um único prompt direto. |
| **Contexto limpo por papel:** separar PM, PO, Devs e QA em sessões ACP isoladas reduz alucinação e evita que o agente "passe pano" para o próprio código. | **Consumo maior de cota e latência:** cada sessão ACP executa um agente completo com vários passos internos — múltiplas iterações pesam no limite da conta. |
| **Sem `GEMINI_API_KEY` separada:** via `agy acp`, você reutiliza sua conta do Antigravity e as skills oficiais do BMAD v7 já instaladas em `.agents/skills/`. | **Dependência de login OAuth local:** ótimo para automação na máquina do dev, mas menos indicado para servidores *headless* ou CI/CD sem autenticação não-interativa. |
| **Artefatos versionáveis e auditáveis:** tudo fica salvo em `_bmad-output/` (`prd.md`, stories, QA gates e checkpoints), fácil de revisar em PR. | **Parsing defensivo obrigatório:** no ACP as respostas chegam em texto livre (sem JSON Schema rígido como na API REST), exigindo validação extra no C#. |
| **Paralelismo nativo em .NET:** `Task.WhenAll` + tipagem forte em C# tornam fácil escalar workers (com `git worktree`) e integrar sistemas internos .NET. | **Setup inicial mais trabalhoso:** exige gerenciar `git worktree`, políticas de permissão por papel e testes automatizados reais para o QA gerar valor. |

---

### Conclusão

Construir uma arquitetura agêntica local eficiente **não significa empilhar dezenas de agentes imitando cargos humanos**. O ganho real aparece quando você combina três princípios simples de engenharia:

1. **Clareza antes de código:** usar o **BMAD-METHOD v7** (skills oficiais em `.agents/skills/` e artefatos em `_bmad-output/`) junto com um ciclo explícito de refinamento humano garante que nenhum agente saia implementando suposições.
2. **Orquestração determinística:** o **Microsoft Agent Framework** tira do LLM a responsabilidade de "lembrar o processo" — quem controla aprovações, paralelismo, retries e Quality Gates é o seu código C# tipado.
3. **Execução desacoplada:** o **ACP (`agy acp`)** evita reinventar a roda, conectando o grafo diretamente a um agente de código completo (Antigravity) sem depender de API keys avulsas.

**Regra prática para decidir quando usar:**
- Para ajustes pontuais e tarefas rápidas, **um único agente direto** continua sendo a escolha certa.
- Para features completas, refatorações maiores ou fluxos autônomos de ponta a ponta (*Requisito → PRD → Stories → Código → Testes → PR*), essa combinação de **Microsoft Agent Framework + BMAD v7 + ACP** entrega previsibilidade, rastreabilidade e qualidade muito superiores a um chat livre.

Se você já está testando **.NET + Microsoft Agent Framework**, **BMAD** ou **ACP** em projetos locais, compartilhe no [GitHub (@devalexsander)](https://github.com/devalexsander) ou nos comentários do LinkedIn o que funcionou — ou travou — no seu cenário.
