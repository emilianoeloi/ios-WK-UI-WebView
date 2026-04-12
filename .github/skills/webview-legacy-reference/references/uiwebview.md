# UIWebView Reference

## Historical Context

UIWebView was the original UIKit WebView API used by many iOS apps before WKWebView matured.
It is important in legacy repositories because many navigation and delegate patterns were built around it.

## Positive Legacy Value

- battle-tested behavior in older apps
- straightforward delegate model for many teams
- useful for understanding migration constraints in long-lived products

## Core API Surface (legacy)

- `loadRequest:`
- `stringByEvaluatingJavaScriptFromString:`
- `UIWebViewDelegate` callbacks:
  - `shouldStartLoadWithRequest:navigationType:`
  - `webViewDidStartLoad:`
  - `webViewDidFinishLoad:`
  - `didFailLoadWithError:`

## Maintenance Guidance

- keep behavior stable when maintaining old flows
- avoid risky broad rewrites without regression strategy
- isolate URL routing checks and keep constants centralized

## In This Repository

See:
- `ios-WK-UI-Webview/ViewControllers/UIWebViewViewController.m`
- `ios-WK-UI-Webview/ViewControllers/FallbackViewController.m`
- `ios-WK-UI-Webview/ViewControllers/UIWebView+WIWebView.m`
