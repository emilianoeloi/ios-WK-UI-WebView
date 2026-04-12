# .github - Configuracao do GitHub Copilot

Esta pasta contem a configuracao do Copilot alinhada ao objetivo real deste repositorio: estudo e manutencao de WebViews legadas em Objective-C com bridge JavaScript.

## Estrutura

### AGENTS.md
Registro dos agentes do projeto:
- `/webview-legacy-analyst`
- `/js-bridge-maintainer`
- `/ios-webview-modernizer`

### copilot-instructions.md
Instrucoes globais de trabalho para este repo legado:
- fluxo WKWebView/UIWebView
- contrato do bridge ObjC <-> JS
- guardrails de compatibilidade e baixo risco

### agents/
Definicoes dos agentes especializados.

### instructions/
Regras de workflow para alteracoes seguras em WebView legado.

### prompts/
Prompts reutilizaveis para:
- analise de fluxo legado
- implementacao de patch focado em bridge/navegacao

### skills/
Skills do projeto:
- `legacy-webview-analysis`
- `legacy-webview-implementation`
- `webview-legacy-reference`
- `update-apple-webview-landscape`
- `concise-output`

## Como usar

1. O Copilot carrega `copilot-instructions.md` automaticamente.
2. Use um agente quando a tarefa tiver foco claro.
3. Em tarefas de risco (bridge, fallback, KVO/delegate), aplique primeiro a skill de analise.
4. Em seguida, aplique a skill de implementacao para patch minimo.

## Regra do repositorio

Mudancas de orientacao e documentacao de processo devem ficar nesta estrutura (`agents`, `instructions`, `skills`, `prompts`) e manter coerencia com o README principal do projeto.
