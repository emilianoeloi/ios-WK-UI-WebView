# WKWebView Reference

## Historical Context

WKWebView became the modern WebKit-based replacement for UIWebView with better performance and architecture.
In legacy projects it often coexists with fallback logic.

## Positive Legacy Value

- clearer process separation and performance characteristics
- richer navigation delegation model
- long-term compatibility for maintained Objective-C apps

## Core API Surface

- `WKWebViewConfiguration`
- `evaluateJavaScript:completionHandler:`
- `WKNavigationDelegate`
- `WKUIDelegate`
- KVO-observed properties in many legacy apps:
  - `loading`
  - `estimatedProgress`
  - `title`

## Maintenance Guidance

- handle delegate lifecycle carefully
- treat observer lifecycle as crash-sensitive area
- keep behavior parity when replacing UIWebView paths

## In This Repository

See:
- `ios-WK-UI-Webview/ViewControllers/WKWebViewViewController.m`
- `ios-WK-UI-Webview/ViewControllers/FallbackViewController.m`
- `ios-WK-UI-Webview/ViewControllers/WKWebView+WIWebView.m`
