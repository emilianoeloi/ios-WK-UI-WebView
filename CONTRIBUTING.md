# Contributing

Obrigado por contribuir com este repositorio.

## Antes de comecar

1. Leia o README.md para entender o objetivo do projeto.
2. Garanta que a mudanca esta alinhada ao contexto legado (WKWebView, UIWebView fallback e JS bridge).
3. Prefira alterar o menor numero de arquivos possivel.

## Como contribuir

1. Abra uma issue descrevendo problema ou proposta.
2. Crie uma branch focada em um unico objetivo.
3. Implemente mudanca minima e validavel.
4. Abra Pull Request usando o template do repositorio.

## Regras de codigo

- Manter padrao Objective-C existente no projeto.
- Nao introduzir migracao de arquitetura sem escopo explicito.
- Nao quebrar contrato do bridge (wvjbscheme e fila de mensagens).
- Centralizar novas constantes em ios-WK-UI-Webview/Constants.h.
- Evitar alteracoes em massa sem necessidade.

## Validacao recomendada

- Build local no Xcode.
- Verificacao manual de navegacao e callbacks bridge.
- Testes unitarios focados quando alterar parsing/routing de mensagens.

## Pull Request

Inclua no PR:

- O que mudou
- Por que mudou
- Riscos conhecidos
- Como validar
- Arquivos impactados

## Escopo fora da contribuicao comum

Evite enviar no mesmo PR:

- refatoracao geral sem objetivo funcional
- mudancas de estilo sem impacto tecnico
- alteracoes acopladas sem relacao direta com o problema
