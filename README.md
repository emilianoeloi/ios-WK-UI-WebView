# ios-WK-UI-WebView

Projeto iOS legado (Objective-C) para estudo e manutencao de fluxo WebView com:

- caminho primario em WKWebView
- fallback em UIWebView (contexto historico)
- comunicacao ObjC <-> JavaScript usando WebViewJavascriptBridge

## Objetivo

Este repositorio existe para demonstrar, comparar e manter comportamentos de navegacao WebView que eram comuns em apps iOS da epoca iOS 8/9, incluindo:

- ciclo de vida de carregamento
- delegacao de navegacao
- redirecionamentos especificos (ex.: fluxo Facebook)
- handshake e fila do bridge JavaScript

## Stack

- Objective-C
- UIKit
- WebKit (WKWebView)
- UIWebView (legado)
- WebViewJavascriptBridge / WKWebViewJavascriptBridge
- Xcode project (.xcodeproj)

## Estrutura do projeto

- ios-WK-UI-Webview/: codigo-fonte da aplicacao
- ios-WK-UI-Webview/ViewControllers/: controladores WK, UI fallback e provider
- ios-WK-UI-Webview/WebViewJavascriptBridge*.{h,m}: bridge ObjC-JS
- ios-WK-UI-Webview/WebViewJavascriptBridge.js.txt: contraparte JS do protocolo
- ios-WK-UI-Webview/Constants.h: constantes centralizadas de URL/padroes
- ios-WK-UI-WebviewTests/: testes unitarios
- ios-WK-UI-WebviewUITests/: testes de UI
- .github/: automacao e configuracao de colaboracao/Copilot

## Fluxos principais

### 1) WKWebView

Implementado em ViewControllers/WKWebViewViewController.m:

- cria WKWebView com configuracao dedicada
- observa loading, estimatedProgress e title
- integra WKWebViewJavascriptBridge para handlers e callbacks
- trata navegacao e casos de forward de URL

### 2) UIWebView

Implementado em ViewControllers/UIWebViewViewController.m:

- carrega URL inicial
- usa UIWebViewDelegate para decidir navegacao
- contem logica legado para detectar fluxo de share/login Facebook

### 3) Fallback dinamico

Implementado em ViewControllers/FallbackViewController.m:

- escolhe WKWebView quando disponivel
- fallback para UIWebView em contexto legado
- delega comportamento por protocolo comum de provider

### 4) Bridge ObjC <-> JS

Arquivos-chave:

- WebViewJavascriptBridgeBase.h/.m
- WebViewJavascriptBridge.h/.m
- WKWebViewJavascriptBridge.h/.m
- WebViewJavascriptBridge.js.txt

Contrato importante:

- esquema: wvjbscheme
- host de fila: __WVJB_QUEUE_MESSAGE__
- alteracoes nesses pontos exigem cuidado para nao quebrar compatibilidade

## Como executar

1. Abra ios-WK-UI-Webview.xcodeproj no Xcode.
2. Selecione um simulador iOS compativel.
3. Build and Run.
4. Valide navegacao WebView e logs de bridge/delegate.

## Configuracao

- URL padrao e padroes de rota ficam em ios-WK-UI-Webview/Constants.h.
- Evite hardcode de literais de URL fora desse arquivo.

## Diretrizes de contribuicao

- Mudancas devem ser pequenas e focadas.
- Preservar semantica do bridge e do fallback legado.
- Evitar refatoracoes amplas sem escopo aprovado.
- Incluir justificativa de risco/regressao em alteracoes de navegacao/delegate/KVO.

Consulte:

- CONTRIBUTING.md
- SECURITY.md
- SUPPORT.md
- .github/pull_request_template.md

## Community health

- Codigo de conduta: CODE_OF_CONDUCT.md
- Contribuicao: CONTRIBUTING.md
- Seguranca: SECURITY.md
- Suporte: SUPPORT.md
- Changelog: CHANGELOG.md

## Estado do projeto

Repositorio de estudo/manutencao de legado. Nao e um template de app moderno.
Mudancas devem priorizar estabilidade e rastreabilidade de comportamento.

## Licenca

MIT. Veja LICENSE.

## Referencias tecnicas

- https://github.com/marcuswestin/WebViewJavascriptBridge
- https://developer.apple.com/documentation/webkit/wkwebview
