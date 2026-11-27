# Hybrid App 中 Web 与 Native 的通信原理

Hybrid App 中 Web（H5）与 App（Native）的通信，核心是通过 **WebView + JSBridge（JavaScript Bridge）** 实现 JavaScript 与原生代码之间的双向调用。

H5 无法直接调用 Android 或 iOS 的原生 API，JSBridge 建立通信机制，使 H5 能够调用相机、定位、文件系统、登录信息等原生能力。

## 一、整体通信架构

``` mermaid
flowchart TD
    A[Web 层：HTML / CSS / JavaScript] <-->|双向通信| B[JSBridge：消息封装、方法映射、回调管理]
    B <-->|WebView 通信接口| C[Native 层：Android / iOS]
    C --> D[相机、定位、存储、登录]
```

WebView 相当于 App 内嵌的浏览器，负责加载、渲染 H5 页面和运行 JavaScript，同时提供与 Native 交互的底层接口。JSBridge 则是在这些接口之上封装的通信协议和调用框架。

## 二、Web 调用 Native 的原理

### 1. 注入 JavaScript 对象

Android 通过 `addJavascriptInterface` 将 Java 对象暴露给 JavaScript。

**Android 端：**

``` java
public class JSBridge {
    @JavascriptInterface
    public String getUserInfo() {
        return "{\"userId\":1001}";
    }
}
webView.getSettings().setJavaScriptEnabled(true);
webView.addJavascriptInterface(new JSBridge(), "NativeBridge");
```

**H5 端：**

``` javascript
const result = window.NativeBridge.getUserInfo();
console.log(JSON.parse(result));
```

``` mermaid
sequenceDiagram
    participant JS as JavaScript
    participant WV as WebView
    participant N as Native
    JS->>WV: getUserInfo()
    WV->>N: 调用 Java 方法
    N-->>WV: 返回 JSON
    WV-->>JS: 返回结果
```

WebView 建立 JavaScript 对象与 Java 对象之间的绑定关系，将 JS 方法调用转发给 Native 执行。该方式支持同步返回，但耗时操作通常应设计为异步调用。

### 2. 拦截 URL Scheme

**H5 端：**

``` javascript
window.location.href = "jsbridge://openCamera?callbackId=1001";
```

**Android 端：**

``` java
@Override
public boolean shouldOverrideUrlLoading(WebView view, String url) {
    if (url.startsWith("jsbridge://")) {
        // 解析 URL，执行对应的 Native 方法
        return true;
    }
    return false;
}
```

``` mermaid
flowchart TD
    A[H5 构造自定义 URL] --> B[WebView 拦截导航请求]
    B --> C[Native 解析方法名和参数]
    C --> D[执行原生相机功能]
```

这种方式并不是真的向服务器发送网络请求，而是利用 WebView 导航拦截机制传递消息。缺点是 URL 长度受限、参数编码复杂、高频调用不方便，更多用于兼容旧版本或特定业务场景。

### 3. MessageHandler / PostMessage

现代 Hybrid App 常用的消息通信方式之一，尤其是 iOS WKWebView。

**iOS 注册消息处理器：**

``` swift
let controller = WKUserContentController()
controller.add(self, name: "nativeBridge")
let config = WKWebViewConfiguration()
config.userContentController = controller
let webView = WKWebView(frame: .zero, configuration: config)
```

**H5 发送消息：**

``` javascript
window.webkit.messageHandlers.nativeBridge.postMessage({
    method: "openCamera",
    params: { quality: 80 },
    callbackId: "1001"
});
```

**iOS 接收消息：**

``` swift
func userContentController(
    _ userContentController: WKUserContentController,
    didReceive message: WKScriptMessage
) {
    print(message.body)
    // 解析 method 和 params，执行原生功能
}
```

这种方式通过 WebView 内置消息通道传递结构化数据，不需要模拟 URL 跳转。Android 也可以使用 `WebMessagePort`、`WebViewCompat.addWebMessageListener` 等接口。

## 三、Native 调用 Web 的原理

Native 通过 WebView 提供的 API 主动执行 JavaScript 代码。

**Android：**

``` java
webView.evaluateJavascript("window.onNativeMessage({status: 200})", null);
// 旧版本方式
webView.loadUrl("javascript:window.onNativeMessage()");
```

**iOS：**

``` swift
webView.evaluateJavaScript("window.onNativeMessage({status: 200})") { result, error in
    print(result as Any)
}
```

**H5 接收消息：**

``` javascript
window.onNativeMessage = function(data) {
    console.log("收到 Native 消息", data);
};
```

本质是 Native 将 JavaScript 代码交给 WebView 的 JavaScript 引擎执行，从而触发 H5 中的函数。

## 四、JSBridge 如何实现异步回调

例如 H5 调用 Native 相机拍照，用户可能需要几秒才能完成操作，无法立即返回结果。JSBridge 通常通过 **callbackId + 回调函数池** 实现异步通信。

``` mermaid
sequenceDiagram
    participant H as H5 / JSBridge
    participant N as Native
    Note over H: 生成 callbackId，保存回调函数
    H->>N: openCamera + callbackId
    Note over N: 打开相机、用户拍照、获取结果
    N-->>H: evaluateJavascript(callbackId, result)
    Note over H: 查找并执行回调，清理回调记录
```

### JSBridge 简化实现

``` javascript
const callbacks = {};
let callbackIndex = 0;
const JSBridge = {
    call(method, params, callback) {
        const callbackId = "cb_" + (++callbackIndex);
        callbacks[callbackId] = callback;
        const message = { method, params, callbackId };
        window.NativeBridge.postMessage(JSON.stringify(message));
    },
    handleCallback(callbackId, result) {
        const callback = callbacks[callbackId];
        if (callback) {
            delete callbacks[callbackId];
            callback(result);
        }
    }
};
window.JSBridge = JSBridge;
```

此示例假设 Android 已注册并暴露 `NativeBridge.postMessage(String)` 方法。

**业务层调用：**

``` javascript
JSBridge.call("openCamera", { quality: 80 }, function(result) {
    console.log("拍照结果：", result);
});
```

**Native 完成拍照后，通过 WebView 执行：**

``` javascript
window.JSBridge.handleCallback("cb_1", {
    code: 0,
    data: { imagePath: "/images/photo.jpg" }
});
```

`callbackId` 是每次请求的唯一标识，用于匹配多个并发异步请求与对应的返回结果。生产环境还需要增加超时、异常处理、页面生命周期管理及安全校验。

## 五、Android 和 iOS 通信方式对比
| 通信方向         | Android                | iOS                    |
| ------------ | ---------------------- | ---------------------- |
| Web → Native | addJavascriptInterface | WKScriptMessageHandler |
| Web → Native | URL Scheme 拦截          | URL Scheme 拦截          |
| Web → Native | WebMessageListener     | postMessage            |
| Native → Web | evaluateJavascript     | evaluateJavaScript     |
| 异步回调         | callbackId             | callbackId             |
| 数据格式         | JSON 等                 | JSON 等                 |
| 页面容器         | WebView                | WKWebView              |

## 六、JSBridge 通信安全问题

-   **域名白名单：** 防止不可信页面调用 Native 接口，同时注意 iframe 来源校验；Android 的 addJavascriptInterface 本身无法识别调用方 frame 的来源。
-   **方法白名单：** 只允许调用明确注册的原生方法。
-   **参数校验：** 防止恶意参数、代码注入等问题。
-   **权限控制：** 相机、定位、文件访问等敏感能力必须进行权限验证。
-   **回调管理：** 防止内存泄漏、重复回调、请求超时。
-   **线程切换：** 根据业务需要切换到 UI 线程或工作线程。
-   **数据序列化：** 安全传递 JSON 数据，避免直接拼接不可信 JavaScript 代码。

## 七、面试回答总结

Hybrid App 中 H5 与 Native 的通信主要依赖 WebView 提供的双向通信能力，并通过 JSBridge 进行统一封装。

H5 调用 Native，主要通过 JavaScript 对象注入、URL Scheme 拦截或者 postMessage 消息机制实现；Native 调用 H5，则主要通过 evaluateJavascript 执行 JavaScript 函数实现。

对于异步通信，JSBridge 会生成唯一的 callbackId，将回调函数保存到回调池中，Native 执行完成后携带 callbackId 返回结果，JSBridge 根据 callbackId 找到对应的回调函数并执行。

**从设计思想上看，JSBridge 类似一套跨语言、跨运行环境的 RPC（远程过程调用）机制，包含消息封装、方法注册、消息分发、参数序列化以及异步回调管理。**
