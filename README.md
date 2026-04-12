# ios-WK-UI-WebView

Repositorio open source de referencia sobre Skills para WebView legado na Apple.

Este projeto combina duas coisas:

- uma base Objective-C real com WKWebView, UIWebView fallback e bridge ObjC-JS
- um hub de Skills reutilizaveis para estudar, manter e migrar fluxos WebView com baixo risco

## Novo objetivo do repositorio

Transformar conhecimento de legado em conhecimento reutilizavel.

Aqui, legado e tratado de forma positiva: estabilidade, contexto historico, rastreabilidade e aprendizado tecnico para manutencao moderna.

## O que voce encontra aqui

1. Codigo legado funcional para estudo de comportamento WebView.
2. Skills especializadas para analise, implementacao e referencia.
3. Referencias historicas e praticas sobre UIWebView, WKWebView e bridge.
4. Padroes de colaboracao para times usando agentes de IA.

## Skills Hub (WebView)

Skill principal:

- .github/skills/webview-legacy-reference/SKILL.md

Referencias da skill:

- .github/skills/webview-legacy-reference/references/uiwebview.md
- .github/skills/webview-legacy-reference/references/wkwebview.md
- .github/skills/webview-legacy-reference/references/webview-javascript-bridge.md
- .github/skills/webview-legacy-reference/references/migration-playbook.md

Skills operacionais do repositorio:

- .github/skills/legacy-webview-analysis/SKILL.md
- .github/skills/legacy-webview-implementation/SKILL.md
- .github/skills/concise-output/SKILL.md

## Como usar as Skills neste repositorio

Fluxo recomendado:

1. Comece por `webview-legacy-reference` para contexto historico e decisao tecnica.
2. Use `legacy-webview-analysis` para mapear risco em delegate, KVO, fallback e bridge.
3. Use `legacy-webview-implementation` para patch minimo e validacao incremental.
4. Atualize referencias quando aprender algo novo e recorrente.

## Compatibilidade com coding agents

### GitHub Copilot

- instrucoes globais: .github/copilot-instructions.md
- instrucoes por caminho: .github/instructions/*.instructions.md
- agentes do repositorio: AGENTS.md

### OpenAI Codex

- padrao de instrucoes com AGENTS.md
- suporte a skills, subagents e MCP

### Claude Code

- usa CLAUDE.md para instrucoes persistentes
- pode importar AGENTS.md para evitar duplicacao

### Google Gemini CLI

- usa GEMINI.md para contexto hierarquico
- suporta comandos reutilizaveis em .gemini/commands/

## Boas praticas de Skills

1. Uma skill por objetivo claro.
2. Regras especificas, curtas e verificaveis.
3. Separar regra global de regra path-specific.
4. Registrar invariantes criticas de contrato.
5. Priorizar mudancas pequenas e reversiveis.
6. Evoluir skills a partir de erros reais repetidos.

## Base tecnica do projeto (Objective-C)

### Stack

- Objective-C
- UIKit
- WebKit (WKWebView)
- UIWebView (legado)
- WebViewJavascriptBridge / WKWebViewJavascriptBridge

### Estrutura principal

- ios-WK-UI-Webview/: codigo da aplicacao
- ios-WK-UI-Webview/ViewControllers/: fluxos WK, UI fallback e provider
- ios-WK-UI-Webview/WebViewJavascriptBridge*.{h,m}: bridge ObjC-JS
- ios-WK-UI-Webview/WebViewJavascriptBridge.js.txt: contraparte JS do protocolo
- ios-WK-UI-Webview/Constants.h: constantes centralizadas
- ios-WK-UI-WebviewTests/: testes unitarios
- ios-WK-UI-WebviewUITests/: testes de UI

### Invariantes de compatibilidade

- scheme do bridge: wvjbscheme
- queue host: __WVJB_QUEUE_MESSAGE__
- handlers e payloads devem manter compatibilidade quando possivel

## Como executar

1. Abra ios-WK-UI-Webview.xcodeproj no Xcode.
2. Selecione simulador iOS compativel.
3. Execute Build and Run.
4. Valide navegacao, callbacks e logs de bridge.

## Governanca open source

- contribuicao: CONTRIBUTING.md
- codigo de conduta: CODE_OF_CONDUCT.md
- seguranca: SECURITY.md
- suporte: SUPPORT.md
- changelog: CHANGELOG.md
- template de PR: .github/pull_request_template.md

## Referencias oficiais

### GitHub Copilot

- https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions

### OpenAI Codex

- https://developers.openai.com/codex
- https://developers.openai.com/codex/guides/agents-md
- https://developers.openai.com/codex/skills

### Claude Code

- https://code.claude.com/docs/en/overview
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills

### Google Gemini CLI

- https://www.geminicli.com/docs/cli/gemini-md
- https://www.geminicli.com/docs/cli/custom-commands
- https://www.geminicli.com/docs/cli/skills

## Licenca

MIT. Veja LICENSE.
