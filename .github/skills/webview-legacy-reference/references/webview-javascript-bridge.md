# WebView JavaScript Bridge Reference

## Why This Matters

Bridge contracts are often the most fragile part of mixed ObjC-JS flows.
This repository uses WebViewJavascriptBridge in both UIWebView and WKWebView paths.

## Contract Elements

- protocol scheme: `wvjbscheme`
- queue host: `__WVJB_QUEUE_MESSAGE__`
- message queue fetch and flush cycle
- handler registration and callback IDs

## Stability Rules

- do not rename handlers casually
- keep payload shape stable when possible
- preserve JS and ObjC contract pair in sync

## In This Repository

ObjC side:
- `ios-WK-UI-Webview/WebViewJavascriptBridgeBase.h`
- `ios-WK-UI-Webview/WebViewJavascriptBridgeBase.m`
- `ios-WK-UI-Webview/WebViewJavascriptBridge.m`
- `ios-WK-UI-Webview/WKWebViewJavascriptBridge.m`

JS side:
- `ios-WK-UI-Webview/WebViewJavascriptBridge.js.txt`
