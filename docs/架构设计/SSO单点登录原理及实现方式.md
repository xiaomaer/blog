# SSO 单点登录原理及实现方式

## 一、什么是 SSO

SSO（Single Sign-On，单点登录）是一种统一身份认证机制。用户只需登录一次，即可访问多个相互信任的业务系统，例如 OA、ERP、CRM、移动 App。

``` mermaid
flowchart TD
 U[用户] --> S[SSO 统一认证中心]
 S --> A[OA 系统]
 S --> B[ERP 系统]
 S --> C[CRM 系统]
 S --> D[移动 App]
```

## 二、核心原理

SSO 通过独立认证中心统一维护用户身份，各业务系统信任认证中心提供的认证结果，而不是共享账号密码。

| 组成          | 作用               |
|---------------|--------------------|
| SSO Server    | 统一认证中心       |
| SSO Client    | 接入认证的业务系统 |
| Ticket / Code | 临时认证凭证       |
| Token         | 身份或资源访问凭证 |
| Session       | 维护登录状态       |
| Cookie        | 保存浏览器会话标识 |

全局会话（Global Session）是认证中心的登录状态；局部会话（Local Session）是各业务系统自己的登录状态。

## 三、SSO 登录流程

### 首次访问系统 A

``` mermaid
sequenceDiagram
 participant U as 浏览器
 participant A as 系统 A
 participant S as 认证中心
 U->>A: 访问业务页面
 A-->>U: 重定向至认证中心
 U->>S: 请求认证
 S-->>U: 返回登录页面
 U->>S: 提交账号密码
 S-->>U: 建立全局会话并返回 Code
 U->>A: 携带 Code 回调
 A->>S: 校验并交换凭证
 S-->>A: 返回身份信息
 A-->>U: 建立局部会话
```

### 再次访问系统 B

``` mermaid
sequenceDiagram
 participant U as 浏览器
 participant B as 系统 B
 participant S as 认证中心
 U->>B: 访问系统 B
 B-->>U: 重定向至 SSO
 U->>S: 自动携带 SSO Cookie
 S-->>U: 已登录，直接返回 Code
 U->>B: 携带 Code 回调
 B->>S: 校验并交换凭证
 S-->>B: 返回用户身份
 B-->>U: 建立局部会话，免登录访问
```

关键：各业务系统不一定共享 Cookie，但都可以通过同一个认证中心识别用户身份。

## 四、五种实现方式

### 1. Cookie + Session 共享

适用于同一主域名下的系统，例如 sso.example.com、oa.example.com、erp.example.com。

``` http
Set-Cookie: sessionId=abc123; Domain=example.com; Path=/; HttpOnly; Secure; SameSite=Lax
```

各系统通过 Redis 共享 Session：

``` json
{
  "session:abc123": {
    "userId": "10001",
    "username": "admin",
    "roles": ["admin"]
  }
}
```

``` mermaid
flowchart TD
 C[浏览器 Cookie] --> A[OA]
 C --> B[ERP]
 C --> D[CRM]
 A --> R[Redis 共享 Session]
 B --> R
 D --> R
```

优点：简单、开发成本低。缺点：不能直接跨主域名共享 Cookie，系统耦合较高，子域名安全问题可能扩大影响范围。

### 2. CAS

CAS（Central Authentication Service）是专门用于单点登录的协议。

| 凭证 | 作用                       |
|------|----------------------------|
| TGT  | 认证中心维护的全局登录凭证 |
| TGC  | 浏览器保存的全局会话标识   |
| ST   | 一次性 Service Ticket      |

``` mermaid
sequenceDiagram
 participant U as 浏览器
 participant A as 业务系统
 participant S as CAS Server
 U->>A: 访问页面
 A-->>U: 302 重定向
 U->>S: 请求登录并完成认证
 S-->>U: 设置 TGC，返回 ST
 U->>A: 携带 ST 访问
 A->>S: 校验 ST
 S-->>A: 返回身份
 A-->>U: 建立局部 Session
```

登录地址：

``` text
https://sso.example.com/cas/login?service=https://oa.example.org/callback
```

回调地址：

``` text
https://oa.example.org/callback?ticket=ST-123456
```

优点：跨域、成熟。缺点：需要独立认证服务，现代移动端和开放 API 场景通常不如 OIDC 灵活。

### 3. JWT + Token

JWT（JSON Web Token）由 Header、Payload、Signature 三部分组成。

``` text
Header.Payload.Signature
```

Payload 示例：

``` json
{
  "sub": "10001",
  "iss": "https://sso.example.com",
  "aud": "oa-api",
  "iat": 1795737600,
  "exp": 1795741200
}
```

``` http
GET /api/user/info HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

服务端验证签名、签发者、受众及有效期。JWT 支持分布式验证，但主动撤销比较复杂，泄露后可能被冒用。

**JWT 本身不是 SSO 协议**，仍需统一认证中心及跨系统认证流程。

### 4. OAuth 2.0 + OIDC（推荐）

| 技术      | 作用                   |
|-----------|------------------------|
| OAuth 2.0 | 授权：允许访问哪些资源 |
| OIDC      | 认证：确认用户是谁     |
| JWT       | 令牌格式               |

推荐 Authorization Code + PKCE。公共客户端必须使用 PKCE，机密客户端也推荐使用。

第一步：跳转认证中心。

``` http
GET https://sso.example.com/authorize
    ?response_type=code
    &client_id=oa-system
    &redirect_uri=https://oa.example.org/callback
    &scope=openid%20profile
    &state=random_state
    &nonce=random_nonce
    &code_challenge=challenge_value
    &code_challenge_method=S256
```

第二步：接收授权码。

``` text
https://oa.example.org/callback?code=AUTH_CODE_123&state=random_state
```

第三步：验证 state，使用 Code 换取 Token。

``` http
POST https://sso.example.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=AUTH_CODE_123&client_id=oa-system&redirect_uri=https://oa.example.org/callback&code_verifier=original_verifier
```

机密客户端还需按照注册方式进行客户端认证。

``` json
{
  "access_token": "access_token_value",
  "refresh_token": "refresh_token_value",
  "id_token": "id_token_value",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

| Token         | 用途                  |
|---------------|-----------------------|
| Access Token  | 访问受保护 API        |
| Refresh Token | 获取新的 Access Token |
| ID Token      | 向客户端证明用户身份  |

第四步：验证 ID Token 签名、issuer、audience、nonce、有效期等信息，建立本地登录状态。

``` mermaid
sequenceDiagram
 participant U as Browser/App
 participant C as 业务客户端
 participant S as 认证中心
 participant R as 资源服务器
 U->>C: 访问业务系统
 C-->>U: 发起授权跳转
 U->>S: 授权请求并完成认证
 S-->>U: 返回 Code
 U->>C: 回调 Code
 C->>S: Code + PKCE Verifier
 S-->>C: Access Token / ID Token
 C->>C: 验证 ID Token
 C->>R: 携带 Access Token
 R-->>C: 返回业务数据
```

### 5. SAML 2.0

基于 XML 的身份认证和身份信息交换标准。

- IdP：身份提供方。
- SP：业务服务提供方。
- Assertion：认证断言。

``` mermaid
sequenceDiagram
 participant U as 浏览器
 participant P as SP
 participant I as IdP
 U->>P: 访问系统
 P-->>U: SAML AuthnRequest
 U->>I: 发起认证
 I-->>U: 登录成功，返回 SAML Response
 U->>P: 提交 SAML Response
 P->>P: 验证签名及断言
 P-->>U: 建立登录会话
```

优点：企业身份联合认证成熟。缺点：XML 协议复杂，移动端和 API 集成不如 OIDC 方便。

## 五、方案对比

| 方式             | 跨主域名 | App 支持 | 场景          |
|------------------|----------|----------|---------------|
| Cookie + Session | 不支持   | 较弱     | 同域内部系统  |
| CAS              | 支持     | 可接入   | 传统企业系统  |
| JWT + 自定义认证 | 可实现   | 支持     | 微服务        |
| OAuth 2.0 + OIDC | 支持     | 支持     | 现代 Web、App |
| SAML 2.0         | 支持     | 较弱     | 企业身份联合  |

## 六、Hybrid App 中的 SSO

Native 已登录时，WebView 中的 H5 如何自动登录？Native 与 WebView 登录状态不一定共享，需要额外的凭证交换机制。

### 方案一：JSBridge 传递短期 Token

``` javascript
// JSBridge 接口示意，需由 Native 实现
const token = await JSBridge.call("getAccessToken");
const response = await fetch("/api/user/info", {
  headers: { Authorization: `Bearer ${token}` }
});
```

Token 暴露在 JS 环境中，需要防范 XSS 和不可信页面调用。不要向 H5 暴露长期 Token 或 Refresh Token。

### 方案二：WebView 注入 Cookie

Native 从服务端获取合法 Web 会话凭证，再设置 Cookie。

Android：

``` java
CookieManager cookieManager = CookieManager.getInstance();
cookieManager.setCookie(
    "https://h5.example.com",
    "sessionId=" + webSessionId
        + "; Path=/; Secure; HttpOnly; SameSite=Lax",
    success -> {
        if (success) {
            webView.loadUrl("https://h5.example.com");
        }
    }
);
```

iOS：

``` swift
WKWebsiteDataStore.default().httpCookieStore
```

应使用实际 WebView 配置对应的 Cookie Store，并等待设置完成后加载页面。

### 方案三：一次性 Ticket（推荐）

``` mermaid
sequenceDiagram
 participant N as Native App
 participant S as SSO Server
 participant W as WebView
 participant H as H5 Server
 N->>S: 使用 Access Token 申请 Ticket
 S-->>N: 返回一次性 Ticket
 N->>W: 打开 H5 免登录地址
 W->>H: 提交 Ticket
 H->>S: 校验并原子化消费 Ticket
 S-->>H: 返回用户身份
 H-->>W: 设置 HttpOnly Cookie
 H-->>W: 重定向业务页面
```

``` http
POST /sso/ticket
Authorization: Bearer ACCESS_TOKEN
Content-Type: application/json

{"target":"h5-system"}
```

``` json
{"ticket":"random_one_time_ticket","expiresIn":60}
```

``` text
https://h5.example.com/sso/login?ticket=xxx
```

服务端验证 Ticket 后设置 Session Cookie，并 302 跳转到不包含 Ticket 的页面。条件允许时优先通过 POST 传递 Ticket，降低 URL 泄露风险。

Ticket 应随机、不可预测、仅使用一次、原子化消费、短期有效（例如 30～60 秒），绑定用户及目标系统，并防止日志和 Referer 泄露。

标准 OIDC Native 登录应优先使用系统浏览器或系统认证会话，而非内嵌 WebView 输入账号密码。

## 七、单点退出 SLO

``` mermaid
flowchart TD
 U[用户退出] --> S[认证中心销毁全局会话]
 S --> A[系统 A 销毁局部会话]
 S --> B[系统 B 销毁局部会话]
 S --> C[系统 C 销毁局部会话]
```

| 方式                 | 原理                                         |
|----------------------|----------------------------------------------|
| Front-Channel Logout | 浏览器通知业务系统退出                       |
| Back-Channel Logout  | 后端接口通知业务系统                         |
| Redis Session 删除   | 删除集中存储的会话                           |
| Token 黑名单         | 标记 Token 失效                              |
| Token 自然过期       | 缩短 Access Token 有效期并撤销 Refresh Token |

仅删除 Cookie 或清除客户端 Token 不代表服务端凭证全部失效。

## 八、企业级技术架构

``` mermaid
flowchart TD
 A[PC Web] --> S[统一认证中心 OIDC / PKCE]
 B[Native App] --> S
 C[Hybrid H5] --> S
 S --> R[Redis Session / Ticket]
 S --> D[用户中心 / 数据库]
 A --> G[API Gateway]
 B --> G
 C --> G
 S -. 提供验签公钥 .-> G
 G --> E[用户服务]
 G --> F[订单服务]
 G --> H[其他服务]
```

| 模块       | 技术选型                              |
|------------|---------------------------------------|
| 认证中心   | Keycloak、Spring Authorization Server |
| 认证协议   | OAuth 2.0 + OIDC                      |
| Web 前端   | Vue / React + OIDC Client             |
| 服务端     | Spring Boot + Spring Security         |
| 网关       | Spring Cloud Gateway                  |
| 登录状态   | Redis                                 |
| 身份凭证   | JWT 或不透明 Token                    |
| Native App | Authorization Code + PKCE             |
| Hybrid H5  | 一次性 Ticket + HttpOnly Cookie       |
| 权限       | RBAC                                  |

各业务服务仍需独立执行业务权限校验。以上为通用架构，代码是原理示例，并非完整生产代码。

## 九、安全注意事项

| 风险               | 解决方案                                 |
|--------------------|------------------------------------------|
| Token 泄露         | HTTPS、短期 Token、安全存储              |
| XSS                | CSP、HttpOnly Cookie、上下文相关输出编码 |
| CSRF               | State、CSRF Token、SameSite              |
| 授权码劫持         | PKCE                                     |
| Ticket 重放        | 一次性凭证、原子化消费                   |
| 非法重定向         | redirect_uri 精确白名单                  |
| JWT 伪造           | 签名校验、算法白名单                     |
| Token 无法及时失效 | 撤销、黑名单或集中校验                   |
| JSBridge 越权      | 域名白名单、接口权限控制                 |

## 十、总结

SSO 的核心是统一认证、全局会话、凭证交换、局部会话及统一退出。现代企业项目推荐 OIDC + OAuth 2.0 + PKCE；Hybrid App 内嵌 H5 推荐一次性 Ticket + Cookie，必要时结合 JSBridge。

## 参考规范

- [OAuth 2.0 Security Best Current Practice（RFC 9700）](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth 2.0 for Native Apps（RFC 8252）](https://www.rfc-editor.org/rfc/rfc8252.html)
