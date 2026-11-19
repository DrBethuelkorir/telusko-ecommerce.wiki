<html>
<body>
<!--StartFragment--><h1><span>Spring Security Wiki: Understanding and Implementing CSRF Tokens</span></h1><p><strong><span>Category:</span></strong><span> Spring Security</span><br><strong><span>Framework:</span></strong><span> Spring Boot 3.x</span><br><strong><span>Java Version:</span></strong><span> Java 21</span><br><strong><span>Security:</span></strong><span> Spring Security 6.x</span><br><strong><span>Topic:</span></strong><span> Cross-Site Request Forgery (CSRF)</span></p><div><hr></div><h1><span>Table of Contents</span></h1><ol start="1"><li><p><span>Introduction to CSRF</span></p></li><li><p><span>What Is Cross-Site Request Forgery?</span></p></li><li><p><span>Understanding How CSRF Attacks Work</span></p></li><li><p><span>Why Does Spring Security Use CSRF Tokens?</span></p></li><li><p><span>Understanding the CSRF Protection Lifecycle</span></p></li><li><p><span>Understanding Your </span><code><span>/token</span></code><span> Endpoint</span></p></li><li><p><span>Understanding the CsrfToken Object</span></p></li><li><p><span>Understanding the HTTP Request and Response</span></p></li><li><p><span>How to Retrieve and Use a CSRF Token</span></p></li><li><p><span>Implementing CSRF Protection in Spring Boot</span></p></li><li><p><span>Testing CSRF Using Postman</span></p></li><li><p><span>Testing CSRF Using Browser Developer Tools</span></p></li><li><p><span>Understanding CSRF Token Manipulation</span></p></li><li><p><span>CSRF Token Rotation and Expiration</span></p></li><li><p><span>CSRF and JWT Authentication</span></p></li><li><p><span>Common CSRF Errors</span></p></li><li><p><span>Best Practices</span></p></li><li><p><span>Key Takeaways</span></p></li><li><p><span>Practical Exercises</span></p></li><li><p><span>Official Documentation</span></p></li></ol><div><hr></div><h1><span>1. Introduction to CSRF</span></h1><p><span>CSRF stands for </span><strong><span>Cross-Site Request Forgery</span></strong><span>.</span></p><p><span>It is a web security vulnerability where an attacker tricks an authenticated user into unknowingly performing an action on another website.</span></p><p><span>For example, imagine you are logged into your banking application:</span></p><pre><code><span>https://bank.example.com</span></code></pre><p><span>You have an active session, meaning the browser has a valid session cookie.</span></p><p><span>While you are still logged in, you visit a malicious website.</span></p><p><span>That website secretly attempts to send a request to your banking application to transfer money.</span></p><p><span>Because your browser automatically attaches applicable cookies to requests, the banking application might mistake the malicious request for a legitimate request from you.</span></p><p><span>This is the fundamental problem CSRF protection solves.</span></p><h2><span>Why is CSRF important?</span></h2><p><span>An application might authenticate users correctly but still be vulnerable to CSRF.</span></p><p><span>Authentication establishes who the user is.</span></p><p><span>CSRF protection helps establish that a state-changing request originated from an expected application interaction rather than being blindly triggered by another website.</span></p><div><hr></div><h1><span>2. What Is Cross-Site Request Forgery?</span></h1><p><span>Consider a banking application with this endpoint:</span></p><pre><code><span>@PostMapping("/transfer")
public String transferMoney(
        @RequestParam double amount,
        @RequestParam String account
) {

    // Transfer money.

    return "Transfer successful";
}</span></code></pre><p><span>A user logs into the banking application.</span></p><p><span>The browser receives a session cookie:</span></p><pre><code><span>Set-Cookie: JSESSIONID=abc123</span></code></pre><p><span>The browser automatically sends that cookie when making applicable requests to the banking website.</span></p><p><span>An attacker creates a malicious HTML page:</span></p><pre><code><span>&lt;form action="https://bank.example.com/transfer"
      method="POST"&gt;

    &lt;input type="hidden"
           name="amount"
           value="10000"&gt;

    &lt;input type="hidden"
           name="account"
           value="attacker-account"&gt;

    &lt;button type="submit"&gt;
        Claim your prize
    &lt;/button&gt;

&lt;/form&gt;</span></code></pre><p><span>If the victim visits the malicious page and submits the form, the browser may send the request with the victim's banking session cookie.</span></p><p><span>The banking application sees:</span></p><pre><code><span>POST /transfer
Cookie: JSESSIONID=abc123</span></code></pre><p><span>Without appropriate CSRF protection, the application might process the transfer.</span></p><p><span>The user never intended to make that transaction.</span></p><p><strong><span>Important:</span></strong><span> The attack does not require the attacker to know the victim's session cookie. The browser sends applicable cookies automatically.</span></p><div><hr></div><h1><span>3. Understanding How CSRF Attacks Work</span></h1><p><span>Let's understand the attack step by step.</span></p><pre><code><span>             VICTIM
                |
                v
       Logs into banking app
                |
                v
       Server creates session
                |
                v
       Browser stores cookie
                |
                v
       Visits malicious website
                |
                v
       Malicious form submitted
                |
                v
       Browser sends request
                |
                v
       Banking server receives it
                |
                v
       Cookie identifies victim
                |
                v
       Unauthorized action?</span></code></pre><p><span>The vulnerability exists because the application relies on the browser's automatically attached authentication cookie without requiring additional proof that the request was intentionally initiated by the legitimate application.</span></p><h2><span>What does the attacker gain?</span></h2><p><span>Depending on the application's functionality, an attacker might attempt to:</span></p><ul><li><p><span>Change account information.</span></p></li><li><p><span>Change passwords.</span></p></li><li><p><span>Transfer money.</span></p></li><li><p><span>Create unauthorized orders.</span></p></li><li><p><span>Delete records.</span></p></li><li><p><span>Change email addresses.</span></p></li><li><p><span>Perform administrative actions.</span></p></li></ul><p><span>CSRF generally targets actions that change server-side state.</span></p><div><hr></div><h1><span>4. Why Does Spring Security Use CSRF Tokens?</span></h1><p><span>Spring Security provides built-in CSRF protection.</span></p><p><span>It uses a token to distinguish legitimate state-changing requests from requests that lack the expected CSRF protection.</span></p><p><span>The idea is simple:</span></p><ol start="1"><li><p><span>The server generates or obtains a CSRF token.</span></p></li><li><p><span>The application makes that token available to the legitimate client.</span></p></li><li><p><span>The client sends the token with state-changing requests.</span></p></li><li><p><span>Spring Security validates the submitted token.</span></p></li><li><p><span>If validation succeeds, the request continues.</span></p></li><li><p><span>If validation fails, Spring Security rejects the request.</span></p></li></ol><p><span>For example:</span></p><pre><code><span>POST /api/users/update
Cookie: JSESSIONID=abc123
X-CSRF-TOKEN: token-value-here</span></code></pre><p><span>Spring Security checks the CSRF token before allowing the request to continue.</span></p><p><span>A request without a valid token normally receives:</span></p><pre><code><span>HTTP/1.1 403 Forbidden</span></code></pre><h2><span>Why not just use the session cookie?</span></h2><p><span>Because the browser automatically attaches applicable cookies to requests.</span></p><p><span>A CSRF token provides additional request-level proof that the client obtained the expected token through the legitimate application interaction.</span></p><p><span>An attacker can cause a browser to send requests to another website, but the same-origin policy normally prevents the attacker from reading the legitimate website's CSRF token.</span></p><div><hr></div><h1><span>5. Understanding the CSRF Protection Lifecycle</span></h1><p><span>Before looking at your Controller, let's understand how Spring Security handles CSRF internally.</span></p><p><span>Spring Security uses several components.</span></p>
Component | Responsibility
-- | --
CsrfFilter | Intercepts requests and performs CSRF validation
CsrfTokenRepository | Loads and saves CSRF tokens
CsrfToken | Represents the CSRF token
CsrfTokenRequestHandler | Handles how tokens are exposed and resolved from requests
CsrfException | Represents a CSRF-related failure

<div><hr></div><h1><span>12. Testing CSRF Using Browser Developer Tools</span></h1><p><span>You can inspect the CSRF mechanism directly in your browser.</span></p><h3><span>Step 1: Open your application</span></h3><p><span>Visit:</span></p><pre><code><span>http://localhost:8080/token</span></code></pre><h3><span>Step 2: Open Developer Tools</span></h3><p><span>On Chrome or Edge:</span></p><pre><code><span>F12</span></code></pre><p><span>Or right-click the page and select:</span></p><pre><code><span>Inspect</span></code></pre><h3><span>Step 3: Open the Network tab</span></h3><p><span>You will see the HTTP request:</span></p><pre><code><span>GET /token</span></code></pre><p><span>Click it.</span></p><h3><span>Step 4: Inspect the response</span></h3><p><span>Open the Response tab.</span></p><p><span>You should see something similar to:</span></p><pre><code><span>{
    "token": "abc123xyz",
    "parameterName": "_csrf",
    "headerName": "X-CSRF-TOKEN"
}</span></code></pre><h3><span>Step 5: Inspect request cookies</span></h3><p><span>Open:</span></p><pre><code><span>Application → Storage → Cookies</span></code></pre><p><span>Look for your application's cookies.</span></p><p><span>With session-based CSRF storage, you should generally find a session cookie such as:</span></p><pre><code><span>JSESSIONID</span></code></pre><p><span>The CSRF token itself is stored in the server-side session by the default session-based repository.</span></p><p><span>The token and session cookie work together.</span></p><div><hr></div><h1><span>13. Understanding CSRF Token Manipulation</span></h1><p><span>The word manipulation here refers to how a client</span></p><!--EndFragment-->
</body>
</html>