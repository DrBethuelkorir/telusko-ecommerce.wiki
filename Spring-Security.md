<html>
<body>
<!--StartFragment--><div><div></div><div><div><p><span>Below is a comprehensive, GitHub/GitLab-ready wiki for your </span><code><span>SecurityConfig.java</span></code><span> file. It explains not only what each line does but also why the configuration is necessary and how Spring Security processes incoming HTTP requests in your E-Commerce REST API.</span></p><h1><span><strong>Security Configuration – Spring Security</strong></span></h1><p><div>Documentation</div> <div>Spring Boot</div> <div>Spring Security 6+</div></p><h2><span><strong>1. Overview</strong></span></h2><p><span>The </span><code><span>SecurityConfig.java</span></code><span> file is responsible for configuring authentication and authorization in our E-Commerce REST API.</span></p><p><span>It defines how users authenticate themselves, which endpoints are publicly accessible, how passwords are stored, and how Spring Security validates incoming requests.</span></p><p><span>Our application uses the following security approach:</span></p><ul><li><div><div><p><span><span><strong>Stateless authentication:</strong></span></span><span> The server does not maintain HTTP sessions for authenticated users.</span></p></div></div></li><li><div><div><p><span><span><strong>HTTP Basic Authentication:</strong></span></span><span> Clients provide their username and password in the HTTP Authorization header.</span></p></div></div></li><li><div><div><p><span><span><strong>Password encryption (hashing):</strong></span></span><span> User passwords are hashed using BCrypt before being stored in the database.</span></p></div></div></li><li><div><div><p><span><span><strong>Database-backed authentication:</strong></span></span><span> A custom </span><code><span>UserDetailsService</span></code><span> retrieves user information from the database through our application's persistence layer, typically using Spring Data JPA.</span></p></div></div></li><li><div><div><p><span><span><strong>Endpoint authorization:</strong></span></span><span> Public endpoints are explicitly permitted, while all other endpoints require authentication.</span></p></div></div></li></ul><h3><span><strong>Security architecture</strong></span></h3><div><div><p><span><span><strong>Client (Postman / Frontend)</strong></span></span></p><p><span>Sends HTTP request with Basic Auth credentials</span></p></div><div></div><div><p><span><span><strong>Spring Security Filter Chain</strong></span></span></p><p><span>Intercepts and validates incoming requests</span></p></div><div></div><div><p><span><span><strong>AuthenticationProvider</strong></span></span></p><p><span>Uses UserDetailsService and BCryptPasswordEncoder</span></p></div><div></div><div><p><span><span><strong>Database (Spring Data JPA)</strong></span></span></p><p><span>Retrieves stored user credentials and roles</span></p></div><div></div><div><p><span><span><strong>Controller Layer</strong></span></span></p><p><span>Processes the authorized request</span></p></div></div><p><span><span><strong>Important:</strong></span></span><span> JPA is not configured directly inside </span><code><span>SecurityConfig.java</span></code><span>. Instead, the custom </span><code><span>UserDetailsService</span></code><span> connects authentication to the application's database-backed user repository.</span></p><div></div><h2><span><strong>2. Core Security Concepts</strong></span></h2><p><span>Before examining the implementation, it is important to understand three major concepts behind this configuration.</span></p><h3><span><strong>2.1 SessionCreationPolicy.STATELESS</strong></span></h3><div><pre dir="ltr"><code>.sessionManagement(session -&gt;
    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
)</code></pre></div><p><span><span><strong>What is a session?</strong></span></span></p><p><span>Traditionally, web applications use HTTP sessions to remember authenticated users.</span></p><p><span>For example:</span></p><ol><li><div><div><p><span>A user logs in.</span></p></div></div></li><li><div><div><p><span>The server authenticates the user.</span></p></div></div></li><li><div><div><p><span>The server creates an HTTP session.</span></p></div></div></li><li><div><div><p><span>A session ID is sent to the client through a cookie.</span></p></div></div></li><li><div><div><p><span>Subsequent requests use that session ID to identify the user.</span></p></div></div></li></ol><p><span>However, our REST API uses stateless authentication.</span></p><p><span><span><strong>What does STATELESS mean?</strong></span></span></p><p><span>It tells Spring Security not to create or use an HTTP session to store the authenticated user's security context between requests.</span></p><p><span>Instead, the client must provide authentication credentials with every protected request.</span></p><p><span>For example:</span></p><div><div><pre dir="ltr"><code>GET /products HTTP/1.1
Host: localhost:8080
Authorization: Basic dXNlcjpwYXNzd29yZA==</code></pre></div></div><p><span>Spring Security authenticates the request using the supplied credentials.</span></p><p><span><span><strong>Why use STATELESS?</strong></span></span></p><ul><li><div><div><p><span>REST APIs should ideally remain independent of server-side HTTP sessions.</span></p></div></div></li><li><div><div><p><span>It makes horizontal scaling easier.</span></p></div></div></li><li><div><div><p><span>Multiple application instances do not need to share HTTP session state.</span></p></div></div></li><li><div><div><p><span>Every request carries its own authentication information.</span></p></div></div></li></ul><p><span><span><strong>Important distinction:</strong></span></span><span> Stateless does not mean that the server cannot access a database. It simply means that authentication state is not maintained through an HTTP session.</span></p><h3><span><strong>2.2 BCryptPasswordEncoder</strong></span></h3><div><pre dir="ltr"><code>@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}</code></pre></div><p><span>When users register, we should never store their original passwords in the database.</span></p><p><span>For example, imagine a user registers with:</span></p><div><div><pre dir="ltr"><code>Email: john@gmail.com
Password: john123</code></pre></div></div><p><span>Storing the password directly is dangerous.</span></p><p><span>Instead, BCrypt transforms the password into a one-way password hash.</span></p><p><span>Example:</span></p><div><div><pre dir="ltr"><code>Original password:
john123

Stored BCrypt hash:
$2a$10$.............................................</code></pre></div></div><p><span>The actual hash is longer and varies because BCrypt generates a random salt.</span></p><p><span><span><strong>Why BCrypt?</strong></span></span></p><ul><li><div><div><p><span>It is designed specifically for password hashing.</span></p></div></div></li><li><div><div><p><span>It incorporates a random salt.</span></p></div></div></li><li><div><div><p><span>It makes brute-force attacks more expensive.</span></p></div></div></li><li><div><div><p><span>It does not provide a reversible way to retrieve the original password.</span></p></div></div></li></ul><p><span><span><strong>How does authentication work?</strong></span></span></p><p><span>When the user logs in:</span></p><ol><li><div><div><p><span>Spring Security retrieves the stored password hash.</span></p></div></div></li><li><div><div><p><span>It receives the password supplied by the client.</span></p></div></div></li><li><div><div><p><span>BCrypt compares the supplied password against the stored hash.</span></p></div></div></li><li><div><div><p><span>If they match, authentication succeeds.</span></p></div></div></li><li><div><div><p><span>Otherwise, authentication fails.</span></p></div></div></li></ol><p><span>For registration, always encode the password:</span></p><div><pre dir="ltr"><code>String encodedPassword =
        passwordEncoder.encode(user.getPassword());

user.setPassword(encodedPassword);
userRepository.save(user);</code></pre></div><p><span>Never compare passwords using ordinary string equality.</span></p><h3><span><strong>2.3 Custom UserDetailsService</strong></span></h3><div><pre dir="ltr"><code>@Autowired
UserDetailsService userDetailsService;</code></pre></div><p><span>Spring Security needs a way to retrieve user information during authentication.</span></p><p><span>By default, Spring Security does not automatically know how your E-Commerce application stores users.</span></p><p><span>That is why we provide a custom </span><code><span>UserDetailsService</span></code><span>.</span></p><p><span>Its responsibility is to:</span></p><ul><li><div><div><p><span>Find a user using their username or email.</span></p></div></div></li><li><div><div><p><span>Retrieve the stored password hash.</span></p></div></div></li><li><div><div><p><span>Retrieve the user's authorities or roles.</span></p></div></div></li><li><div><div><p><span>Return the user information in a format Spring Security understands.</span></p></div></div></li></ul><p><span>Example implementation:</span></p><div><pre dir="ltr"><code>@Service
public class MyUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email)
            throws UsernameNotFoundException {

        User user = userRepository.findByEmail(email)
                .orElseThrow(() -&gt;
                    new UsernameNotFoundException(
                        "User not found: " + email
                    )
                );

        return org.springframework.security.core.userdetails.User
                .withUsername(user.getEmail())
                .password(user.getPassword())
                .authorities("ROLE_USER")
                .build();
    }
}</code></pre></div><p><span>Here:</span></p><ul><li><div><div><p><code><span>loadUserByUsername()</span></code><span> is called by Spring Security.</span></p></div></div></li><li><div><div><p><code><span>findByEmail()</span></code><span> retrieves the user from the database.</span></p></div></div></li><li><div><div><p><code><span>user.getPassword()</span></code><span> returns the stored BCrypt hash.</span></p></div></div></li><li><div><div><p><code><span>authorities()</span></code><span> defines the permissions associated with the user.</span></p></div></div></li></ul><p><span><span><strong>Note:</strong></span></span><span> The example assumes your application uses email as its username and assigns every registered user the </span><code><span>USER</span></code><span> role. Adapt it to your actual entity and role model.</span></p><div></div><h2><span><strong>3. Code Breakdown: SecurityConfig.java</strong></span></h2><p><span>Let's examine the actual configuration.</span></p><h3><span><strong>3.1 Class-level annotations</strong></span></h3><div><pre dir="ltr"><code>@Configuration
@EnableWebSecurity
public class SecurityConfig {</code></pre></div><p><span><code><span>@Configuration</span></code></span></p><p><span>Indicates that this class contains Spring configuration.</span></p><p><span>Spring scans this class and registers the beans defined inside it in the application context.</span></p><p><span><code><span>@EnableWebSecurity</span></code></span></p><p><span>Enables Spring Security's web security integration.</span></p><p><span>It allows Spring Security to intercept HTTP requests and apply authentication and authorization rules.</span></p><h3><span><strong>3.2 Injecting UserDetailsService</strong></span></h3><div><pre dir="ltr"><code>@Autowired
UserDetailsService userDetailsService;</code></pre></div><p><span>This injects our custom </span><code><span>UserDetailsService</span></code><span> implementation.</span></p><p><span>Spring uses it to retrieve user information during authentication.</span></p><p><span>For example, when someone accesses </span><code><span>/products</span></code><span>, Spring Security uses this service to look up their credentials.</span></p><h3><span><strong>3.3 Configuring the SecurityFilterChain</strong></span></h3><p><span>This is the most important method in the class.</span></p><div><pre dir="ltr"><code>@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http)
        throws Exception {

    http
        .csrf(customizer -&gt; customizer.disable())

        .httpBasic(Customizer.withDefaults())

        .authorizeHttpRequests(request -&gt; request
            .requestMatchers(HttpMethod.POST, "/users/users").permitAll()
            .anyRequest().authenticated()
        )

        .sessionManagement(session -&gt;
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
        );

    return http.build();
}</code></pre></div><p><span>Let's understand each configuration.</span></p><p><span><span><strong>A. CSRF configuration</strong></span></span></p><div><pre dir="ltr"><code>.csrf(customizer -&gt; customizer.disable())</code></pre></div><p><span>CSRF stands for Cross-Site Request Forgery.</span></p><p><span>It is an attack in which a malicious website tricks an authenticated user's browser into submitting an unwanted request to another website.</span></p><p><span>For example:</span></p><ol><li><div><div><p><span>A user logs into an online banking application.</span></p></div></div></li><li><div><div><p><span>Their browser stores an authentication cookie.</span></p></div></div></li><li><div><div><p><span>They visit a malicious website.</span></p></div></div></li><li><div><div><p><span>That website attempts to make an unwanted money transfer request.</span></p></div></div></li><li><div><div><p><span>The browser may automatically attach the banking application's authentication cookie.</span></p></div></div></li></ol><p><span>CSRF protection helps prevent this type of attack.</span></p><p><span><span><strong>Why are we disabling it?</strong></span></span></p><p><span>Our API uses HTTP Basic Authentication and stateless request handling rather than cookie-based session authentication.</span></p><p><span>The client explicitly supplies credentials in the Authorization header with every request.</span></p><p><span>This reduces the typical CSRF risk associated with automatically attached authentication cookies.</span></p><p><span>However, disabling CSRF is appropriate only when the API is not relying on browser-managed credentials such as automatically sent cookies. If your frontend uses cookies for authentication, CSRF protection should be retained and configured properly.</span></p><p><span><span><strong>B. HTTP Basic Authentication</strong></span></span></p><div><pre dir="ltr"><code>.httpBasic(Customizer.withDefaults())</code></pre></div><p><span>This enables HTTP Basic Authentication.</span></p><p><span>The client sends a username and password encoded using Base64.</span></p><p><span>Example:</span></p><div><div><pre dir="ltr"><code>Authorization: Basic am9obkBnbWFpbC5jb206am9objEyMw==</code></pre></div></div><p><span>The decoded value is:</span></p><div><div><pre dir="ltr"><code>john@gmail.com:john123</code></pre></div></div><p><span>Spring Security extracts these credentials and passes them to the authentication system.</span></p><p><span><span><strong>Important:</strong></span></span><span> Base64 is encoding, not encryption. Always use HTTPS in production to protect credentials during transmission.</span></p><p><span><span><strong>C. Authorization configuration</strong></span></span></p><div><pre dir="ltr"><code>.authorizeHttpRequests(request -&gt; request

    .requestMatchers(HttpMethod.POST, "/users/users").permitAll()

    .anyRequest().authenticated()
)</code></pre></div><p><span>This section determines which requests are allowed and which require authentication.</span></p><p><span>Let's examine the two rules.</span></p><p><span><span><strong>Rule 1: Public registration endpoint</strong></span></span></p><div><pre dir="ltr"><code>.requestMatchers(HttpMethod.POST, "/users/users").permitAll()</code></pre></div><p><span>This allows anyone to send a POST request to </span><code><span>/users/users</span></code><span> without authenticating.</span></p><p><span>Why?</span></p><p><span>New customers must be able to create accounts before they have login credentials.</span></p><p><span>If authentication were required for registration, new users would be unable to register.</span></p><p><span>Example:</span></p><div><div><pre dir="ltr"><code>POST /users/users</code></pre></div></div><p><span>No Authorization header is required.</span></p><p><span><span><strong>Rule 2: All other endpoints</strong></span></span></p><div><pre dir="ltr"><code>.anyRequest().authenticated()</code></pre></div><p><span>This means every other request must be authenticated.</span></p><p><span>For example:</span></p><div><div>
Endpoint | Authentication required?
-- | --
POST /users/users | No
GET /products | Yes
POST /products | Yes
GET /users/profile | Yes
DELETE /products/1 | Yes

</div></div><h3><strong>Final takeaway</strong></h3><p>The <code>SecurityConfig.java</code> file acts as the security gatekeeper of our E-Commerce REST API.</p><p>Every incoming HTTP request passes through Spring Security before reaching the controller. Spring Security determines whether the request is public, whether the supplied credentials are valid, and whether the authenticated user has the required permissions.</p><p>This separation ensures that security responsibilities are handled centrally rather than being repeated inside every controller.</p><div></div><h2><strong>10. Suggested Project Documentation Structure</strong></h2><p>As your E-Commerce REST API grows, I recommend organizing your GitHub/GitLab Wiki into separate documentation pages:</p><div><div><p><span><strong>E-Commerce API – Wiki</strong></span></p></div><div></div><div><p><code>01-Security-Configuration.md</code></p></div><p>The SecurityConfig.java documentation covered in this page.</p><div></div><div><p><code>02-User-Authentication.md</code></p></div><p>Registration, login, UserDetailsService and AuthenticationProvider.</p><div></div><div><p><code>03-Password-Hashing.md</code></p></div><p>BCrypt, password encoding, matching and security practices.</p><div></div><div><p><code>04-Role-Based-Authorization.md</code></p></div><p>USER, ADMIN, authorities and endpoint restrictions.</p><div></div><div><p><code>05-Spring-Security-Request-Lifecycle.md</code></p></div><p>Security filters, authentication flow and SecurityContext.</p></div><p><span><strong>My recommendation:</strong></span> Keep each wiki focused on one security responsibility. This will make your documentation easier for other developers to understand, maintain and extend as the E-Commerce API develops.</p></div></div></div><div></div><!--EndFragment-->
</body>
</html>Below is a comprehensive, GitHub/GitLab-ready wiki for your `SecurityConfig.java` file. It explains not only what each line does but also why the configuration is necessary and how Spring Security processes incoming HTTP requests in your E-Commerce REST API.

# **Security Configuration – Spring Security**



Documentation

Spring Boot

Spring Security 6+



## **1. Overview**

The `SecurityConfig.java` file is responsible for configuring authentication and authorization in our E-Commerce REST API.

It defines how users authenticate themselves, which endpoints are publicly accessible, how passwords are stored, and how Spring Security validates incoming requests.

Our application uses the following security approach:

- **Stateless authentication:** The server does not maintain HTTP sessions for authenticated users.
- **HTTP Basic Authentication:** Clients provide their username and password in the HTTP Authorization header.
- **Password encryption (hashing):** User passwords are hashed using BCrypt before being stored in the database.
- **Database-backed authentication:** A custom `UserDetailsService` retrieves user information from the database through our application's persistence layer, typically using Spring Data JPA.
- **Endpoint authorization:** Public endpoints are explicitly permitted, while all other endpoints require authentication.

### **Security architecture**

**Client (Postman / Frontend)**

Sends HTTP request with Basic Auth credentials

**Spring Security Filter Chain**

Intercepts and validates incoming requests

**AuthenticationProvider**

Uses UserDetailsService and BCryptPasswordEncoder

**Database (Spring Data JPA)**

Retrieves stored user credentials and roles

**Controller Layer**

Processes the authorized request

**Important:** JPA is not configured directly inside `SecurityConfig.java`. Instead, the custom `UserDetailsService` connects authentication to the application's database-backed user repository.

## **2. Core Security Concepts**

Before examining the implementation, it is important to understand three major concepts behind this configuration.

### **2.1 SessionCreationPolicy.STATELESS**

```
.sessionManagement(session ->
    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
)
```

**What is a session?**

Traditionally, web applications use HTTP sessions to remember authenticated users.

For example:

1. A user logs in.
2. The server authenticates the user.
3. The server creates an HTTP session.
4. A session ID is sent to the client through a cookie.
5. Subsequent requests use that session ID to identify the user.

However, our REST API uses stateless authentication.

**What does STATELESS mean?**

It tells Spring Security not to create or use an HTTP session to store the authenticated user's security context between requests.

Instead, the client must provide authentication credentials with every protected request.

For example:

```
GET /products HTTP/1.1
Host: localhost:8080
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

Spring Security authenticates the request using the supplied credentials.

**Why use STATELESS?**

- REST APIs should ideally remain independent of server-side HTTP sessions.
- It makes horizontal scaling easier.
- Multiple application instances do not need to share HTTP session state.
- Every request carries its own authentication information.

**Important distinction:** Stateless does not mean that the server cannot access a database. It simply means that authentication state is not maintained through an HTTP session.

### **2.2 BCryptPasswordEncoder**

```
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

When users register, we should never store their original passwords in the database.

For example, imagine a user registers with:

```
Email: john@gmail.com
Password: john123
```

Storing the password directly is dangerous.

Instead, BCrypt transforms the password into a one-way password hash.

Example:

```
Original password:
john123

Stored BCrypt hash:
$2a$10$.............................................
```

The actual hash is longer and varies because BCrypt generates a random salt.

**Why BCrypt?**

- It is designed specifically for password hashing.
- It incorporates a random salt.
- It makes brute-force attacks more expensive.
- It does not provide a reversible way to retrieve the original password.

**How does authentication work?**

When the user logs in:

1. Spring Security retrieves the stored password hash.
2. It receives the password supplied by the client.
3. BCrypt compares the supplied password against the stored hash.
4. If they match, authentication succeeds.
5. Otherwise, authentication fails.

For registration, always encode the password:

```
String encodedPassword =
        passwordEncoder.encode(user.getPassword());

user.setPassword(encodedPassword);
userRepository.save(user);
```

Never compare passwords using ordinary string equality.

### **2.3 Custom UserDetailsService**

```
@Autowired
UserDetailsService userDetailsService;
```

Spring Security needs a way to retrieve user information during authentication.

By default, Spring Security does not automatically know how your E-Commerce application stores users.

That is why we provide a custom `UserDetailsService`.

Its responsibility is to:

- Find a user using their username or email.
- Retrieve the stored password hash.
- Retrieve the user's authorities or roles.
- Return the user information in a format Spring Security understands.

Example implementation:

```
@Service
public class MyUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email)
            throws UsernameNotFoundException {

        User user = userRepository.findByEmail(email)
                .orElseThrow(() ->
                    new UsernameNotFoundException(
                        "User not found: " + email
                    )
                );

        return org.springframework.security.core.userdetails.User
                .withUsername(user.getEmail())
                .password(user.getPassword())
                .authorities("ROLE_USER")
                .build();
    }
}
```

Here:

- `loadUserByUsername()` is called by Spring Security.
- `findByEmail()` retrieves the user from the database.
- `user.getPassword()` returns the stored BCrypt hash.
- `authorities()` defines the permissions associated with the user.

**Note:** The example assumes your application uses email as its username and assigns every registered user the `USER` role. Adapt it to your actual entity and role model.

## **3. Code Breakdown: SecurityConfig.java**

Let's examine the actual configuration.

### **3.1 Class-level annotations**

```
@Configuration
@EnableWebSecurity
public class SecurityConfig {
```

`@Configuration`

Indicates that this class contains Spring configuration.

Spring scans this class and registers the beans defined inside it in the application context.

`@EnableWebSecurity`

Enables Spring Security's web security integration.

It allows Spring Security to intercept HTTP requests and apply authentication and authorization rules.

### **3.2 Injecting UserDetailsService**

```
@Autowired
UserDetailsService userDetailsService;
```

This injects our custom `UserDetailsService` implementation.

Spring uses it to retrieve user information during authentication.

For example, when someone accesses `/products`, Spring Security uses this service to look up their credentials.

### **3.3 Configuring the SecurityFilterChain**

This is the most important method in the class.

```
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http)
        throws Exception {

    http
        .csrf(customizer -> customizer.disable())

        .httpBasic(Customizer.withDefaults())

        .authorizeHttpRequests(request -> request
            .requestMatchers(HttpMethod.POST, "/users/users").permitAll()
            .anyRequest().authenticated()
        )

        .sessionManagement(session ->
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
        );

    return http.build();
}
```

Let's understand each configuration.

**A. CSRF configuration**

```
.csrf(customizer -> customizer.disable())
```

CSRF stands for Cross-Site Request Forgery.

It is an attack in which a malicious website tricks an authenticated user's browser into submitting an unwanted request to another website.

For example:

1. A user logs into an online banking application.
2. Their browser stores an authentication cookie.
3. They visit a malicious website.
4. That website attempts to make an unwanted money transfer request.
5. The browser may automatically attach the banking application's authentication cookie.

CSRF protection helps prevent this type of attack.

**Why are we disabling it?**

Our API uses HTTP Basic Authentication and stateless request handling rather than cookie-based session authentication.

The client explicitly supplies credentials in the Authorization header with every request.

This reduces the typical CSRF risk associated with automatically attached authentication cookies.

However, disabling CSRF is appropriate only when the API is not relying on browser-managed credentials such as automatically sent cookies. If your frontend uses cookies for authentication, CSRF protection should be retained and configured properly.

**B. HTTP Basic Authentication**

```
.httpBasic(Customizer.withDefaults())
```

This enables HTTP Basic Authentication.

The client sends a username and password encoded using Base64.

Example:

```
Authorization: Basic am9obkBnbWFpbC5jb206am9objEyMw==
```

The decoded value is:

```
john@gmail.com:john123
```

Spring Security extracts these credentials and passes them to the authentication system.

**Important:** Base64 is encoding, not encryption. Always use HTTPS in production to protect credentials during transmission.

**C. Authorization configuration**

```
.authorizeHttpRequests(request -> request

    .requestMatchers(HttpMethod.POST, "/users/users").permitAll()

    .anyRequest().authenticated()
)
```

This section determines which requests are allowed and which require authentication.

Let's examine the two rules.

**Rule 1: Public registration endpoint**

```
.requestMatchers(HttpMethod.POST, "/users/users").permitAll()
```

This allows anyone to send a POST request to `/users/users` without authenticating.

Why?

New customers must be able to create accounts before they have login credentials.

If authentication were required for registration, new users would be unable to register.

Example:

```
POST /users/users
```

No Authorization header is required.

**Rule 2: All other endpoints**

```
.anyRequest().authenticated()
```

This means every other request must be authenticated.

For example:

| Endpoint             | Authentication required? |
| -------------------- | ------------------------ |
| POST `/users/users`  | No                       |
| GET `/products`      | Yes                      |
| POST `/products`     | Yes                      |
| GET `/users/profile` | Yes                      |
| DELETE `/products/1` | Yes                      |

Notice that authentication and authorization are different:

- Authentication: Who are you?
- Authorization: What are you allowed to do?

At this stage, your configuration checks authentication but does not yet restrict product management to administrators.

**D. Session management**

```
.sessionManagement(session ->
    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
)
```

As discussed earlier, this ensures that Spring Security does not use HTTP sessions to maintain authentication state between requests.

**E. Building the filter chain**

```
return http.build();
```

This finalizes the security configuration and creates the `SecurityFilterChain` bean.

Spring Security uses this filter chain to intercept and process incoming HTTP requests.

### **3.4 PasswordEncoder Bean**

```
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Registers BCrypt as the application's password encoder.

Other application components can inject this bean when they need to encode or verify passwords.

Example:

```
@Autowired
private PasswordEncoder passwordEncoder;
```

### **3.5 AuthenticationProvider Bean**

```
@Bean
public AuthenticationProvider authenticationProvider() {

    DaoAuthenticationProvider provider =
            new DaoAuthenticationProvider(userDetailsService);

    provider.setPasswordEncoder(passwordEncoder());

    return provider;
}
```

This configures the authentication mechanism that connects Spring Security to our database-backed user service.

Let's break it down.

**Step 1: Create DaoAuthenticationProvider**

```
DaoAuthenticationProvider provider =
        new DaoAuthenticationProvider(userDetailsService);
```

`DaoAuthenticationProvider` is a Spring Security implementation that authenticates users using a `UserDetailsService`.

It retrieves user details from the database-backed service.

**Step 2: Set the password encoder**

```
provider.setPasswordEncoder(passwordEncoder());
```

This tells the provider to use BCrypt when verifying passwords.

Without the correct password encoder, authentication may fail even when the user supplies the correct password.

**Step 3: Return the provider**

```
return provider;
```

Registers the authentication provider as a Spring bean.

Spring Security can then use it during authentication.

## **4. Understanding the Complete Request Lifecycle**

Now let's connect everything.

Imagine a customer wants to access:

```
GET /products
```

What happens internally?

1. **Client sends an HTTP request**

   The request arrives with an Authorization header containing Basic Auth credentials.
2. **Spring Security Filter Chain intercepts it**

   The request passes through Spring Security's security filters before reaching the controller.
3. **BasicAuthenticationFilter extracts credentials**

   Spring Security extracts the username and password from the Authorization header.
4. **AuthenticationProvider authenticates the user**

   `DaoAuthenticationProvider` delegates user lookup to `UserDetailsService`.
5. **UserDetailsService queries the database**

   The service retrieves the user and their stored password hash through the repository.
6. **BCrypt validates the password**

   The supplied password is checked against the stored hash.
7. **SecurityContext is populated**

   If authentication succeeds, Spring Security stores the authenticated principal and authorities in the current request's security context.
8. **Authorization is checked**

   Spring Security verifies whether the request is allowed.
9. **Request reaches the Controller**

   If all checks pass, the request proceeds to the `/products` controller method.

If authentication fails, Spring Security normally returns:

```
HTTP/1.1 401 Unauthorized
```

If authentication succeeds but the user lacks the required authority, the response is:

```
HTTP/1.1 403 Forbidden
```

## **5. Step-by-Step Testing Examples**

Let's test the security configuration using Postman and cURL.

For these examples, assume your Spring Boot application runs on:

```
http://localhost:8080
```

### **5.1 Register a new user**

Public endpoint

Registration does not require authentication.

**Request details**

| Property      | Value                               |
| ------------- | ----------------------------------- |
| Method        | POST                                |
| URL           | `http://localhost:8080/users/users` |
| Authorization | None                                |
| Content-Type  | application/json                    |

Example request body:

```
{
    "name": "John Doe",
    "email": "john@gmail.com",
    "password": "john123"
}
```

**Using cURL**

```
curl -X POST http://localhost:8080/users/users \
-H "Content-Type: application/json" \
-d '{
    "name": "John Doe",
    "email": "john@gmail.com",
    "password": "john123"
}'
```

Expected result:

```
HTTP/1.1 201 Created
```

Your actual response depends on how your registration controller is implemented.

**Important:** Your registration service must encode the password before saving the user.

```
user.setPassword(
    passwordEncoder.encode(user.getPassword())
);
```

### **5.2 Access the protected products endpoint**

Authentication required

Now let's access the products endpoint.

**Request details**

| Property      | Value                            |
| ------------- | -------------------------------- |
| Method        | GET                              |
| URL           | `http://localhost:8080/products` |
| Authorization | Basic Auth                       |

**Using Postman**

**Postman request configuration**

Example

[[Spring Security - Basic Authentication](https://images.openai.com/static-rsc-4/t7zgZLa5hyUtUsuwxCbHngnQk7X8J6DOO3p_t_D7uI15WnmGoFwWUJSKAChkgWxBD4J2x4nErD2yRzaeTn3A4Jm18uzHLw3TkkQQRldD7aK3eTW5HSVGOZ3Ws4DFefLJBG-WAY-2zmFA9OqC1emRyUX_pQ8xQFx6ZxxdyQcfafw?purpose=inline)](https://images.openai.com/static-rsc-4/t7zgZLa5hyUtUsuwxCbHngnQk7X8J6DOO3p_t_D7uI15WnmGoFwWUJSKAChkgWxBD4J2x4nErD2yRzaeTn3A4Jm18uzHLw3TkkQQRldD7aK3eTW5HSVGOZ3Ws4DFefLJBG-WAY-2zmFA9OqC1emRyUX_pQ8xQFx6ZxxdyQcfafw?purpose=inline)

[[tutorialspoint.com](https://www.tutorialspoint.com/spring_security/spring_security_basic_authentication.htm?utm_source=chatgpt.com)](https://www.tutorialspoint.com/spring_security/spring_security_basic_authentication.htm?utm_source=chatgpt.com)

1. Open Postman.
2. Create a GET request.
3. Enter `http://localhost:8080/products`.
4. Open the Authorization tab.
5. Select Basic Auth.
6. Enter your registered email and password.
7. Click Send.

**Using cURL**

```
curl -X GET http://localhost:8080/products \
-u "john@gmail.com:john123"
```

Expected result if authentication succeeds:

```
HTTP/1.1 200 OK
```

The response body depends on your products controller.

### **5.3 Test without authentication**

Try accessing the same endpoint without credentials:

```
curl -X GET http://localhost:8080/products
```

Expected response:

```
HTTP/1.1 401 Unauthorized
```

This confirms that the endpoint is protected.

### **5.4 Test with incorrect credentials**

```
curl -X GET http://localhost:8080/products \
-u "john@gmail.com:wrongpassword"
```

Expected response:

```
HTTP/1.1 401 Unauthorized
```

This confirms that Spring Security rejects invalid credentials.

## **6. How to Protect a New Endpoint**

Currently, your configuration allows any authenticated user to access every protected endpoint.

However, an E-Commerce application will eventually need different user roles.

For example:

- `USER`: Can browse products and place orders.
- `ADMIN`: Can create, update, and delete products.
- `SELLER`: Can manage their own products.

Spring Security allows us to implement role-based authorization.

### **6.1 Add ADMIN authorization**

Suppose we want only administrators to create products.

Modify your authorization configuration:

```
.authorizeHttpRequests(request -> request

    .requestMatchers(HttpMethod.POST, "/users/users")
        .permitAll()

    .requestMatchers(HttpMethod.POST, "/products")
        .hasRole("ADMIN")

    .anyRequest()
        .authenticated()
)
```

Now:

| Request              | Required permission |
| -------------------- | ------------------- |
| POST `/users/users`  | Public              |
| GET `/products`      | Authenticated       |
| POST `/products`     | ADMIN               |
| PUT `/products/1`    | Authenticated       |
| DELETE `/products/1` | Authenticated       |

You can protect additional endpoints:

```
.authorizeHttpRequests(request -> request

    .requestMatchers(HttpMethod.POST, "/users/users")
        .permitAll()

    .requestMatchers(HttpMethod.POST, "/products")
        .hasRole("ADMIN")

    .requestMatchers(HttpMethod.PUT, "/products/**")
        .hasRole("ADMIN")

    .requestMatchers(HttpMethod.DELETE, "/products/**")
        .hasRole("ADMIN")

    .anyRequest()
        .authenticated()
)
```

### **6.2 Understanding hasRole()**

```
.hasRole("ADMIN")
```

Spring Security automatically adds the `ROLE_` prefix when checking roles.

Therefore:

```
.hasRole("ADMIN")
```

is equivalent to:

```
.hasAuthority("ROLE_ADMIN")
```

Your `UserDetailsService` must return the corresponding authority.

For example:

```
return User.withUsername(user.getEmail())
        .password(user.getPassword())
        .roles("ADMIN")
        .build();
```

This creates the authority:

```
ROLE_ADMIN
```

**Important:** Do not simply assign every registered user the ADMIN role. Store roles in your database and retrieve them when loading user details.

## **7. Troubleshooting and Best Practices**

### **7.1 Passwords are not hashed correctly**

**Problem:**

A user registers successfully but cannot log in.

Possible cause:

Your registration logic stores the raw password instead of a BCrypt hash.

Incorrect:

```
user.setPassword(request.getPassword());
```

Correct:

```
user.setPassword(
    passwordEncoder.encode(request.getPassword())
);
```

Remember that BCrypt hashes are salted, meaning the same password can produce different hashes.

Never compare two BCrypt hashes using `equals()`.

Use:

```
passwordEncoder.matches(
    rawPassword,
    storedPasswordHash
);
```

### **7.2 Duplicate users**

**Problem:**

A user attempts to register with an email address that already exists.

This can cause a database constraint violation.

For example:

```
john@gmail.com
```

already exists.

Before saving a new user, check whether the email exists:

```
if (userRepository.existsByEmail(request.getEmail())) {
    throw new RuntimeException("Email already exists");
}
```

Also enforce a unique constraint on the email column in the database.

For example:

```
@Column(unique = true, nullable = false)
private String email;
```

**Best practice:** Application-level validation improves the user experience, while the database unique constraint protects data integrity against concurrent registration requests.

### **7.3 401 Unauthorized**

Possible causes:

- Incorrect username or password.
- User does not exist in the database.
- Password was not encoded correctly.
- `UserDetailsService` is retrieving the wrong user.
- Authentication provider is not configured as expected.

### **7.4 403 Forbidden**

This means the user has been authenticated but does not have sufficient permissions.

For example:

A user with `ROLE_USER` attempts to access:

```
.requestMatchers(HttpMethod.POST, "/products")
.hasRole("ADMIN")
```

Spring Security rejects the request with 403.

### **7.5 Registration endpoint returns 401**

Check the URL and HTTP method.

Your configuration permits:

```
.requestMatchers(HttpMethod.POST, "/users/users").permitAll()
```

It does not automatically permit:

```
GET /users/users
```

or:

```
POST /users/register
```

The HTTP method and URL must match the configured rule.

### **7.6 Important security best practices**

For a production E-Commerce API:

1. Always use HTTPS.
2. Never store plain-text passwords.
3. Never expose password hashes in API responses.
4. Validate registration data using Bean Validation or another validation framework.
5. Enforce unique email addresses in the database.
6. Implement role-based authorization.
7. Keep CSRF enabled if using cookie-based authentication.
8. Consider rate limiting login attempts.
9. Avoid exposing sensitive authentication errors.
10. Store database credentials and secrets in environment variables.

## **8. Important Improvements to the Current Configuration**

Your implementation is a good starting point for learning Spring Security. However, there are a few improvements worth making as the application grows.

### **8.1 Explicitly register the AuthenticationProvider**

You have created an `AuthenticationProvider` bean, but your `SecurityFilterChain` does not explicitly reference it.

For clarity, you can register it directly:

```
@Bean
public SecurityFilterChain securityFilterChain(
        HttpSecurity http,
        AuthenticationProvider authenticationProvider
) throws Exception {

    http
        .csrf(csrf -> csrf.disable())

        .authenticationProvider(authenticationProvider)

        .httpBasic(Customizer.withDefaults())

        .authorizeHttpRequests(request -> request
            .requestMatchers(HttpMethod.POST, "/users/users")
                .permitAll()
            .anyRequest()
                .authenticated()
        )

        .sessionManagement(session ->
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
        );

    return http.build();
}
```

This makes the intended authentication provider explicit.

### **8.2 Consider using constructor injection**

Instead of field injection:

```
@Autowired
UserDetailsService userDetailsService;
```

Prefer constructor injection:

```
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final UserDetailsService userDetailsService;

    public SecurityConfig(UserDetailsService userDetailsService) {
        this.userDetailsService = userDetailsService;
    }
}
```

Constructor injection makes dependencies explicit and improves testability.

### **8.3 Understand the limitations of HTTP Basic Authentication**

HTTP Basic Authentication sends the username and password with every request.

Although it is simple and useful for learning, production applications with browser-based frontends and mobile clients may benefit from token-based authentication.

For example:

- JWT (JSON Web Token).
- OAuth 2.0.
- OpenID Connect.

A JWT-based architecture can allow a client to authenticate once and subsequently send a signed token rather than repeatedly sending the original password.

However, JWT introduces additional responsibilities, including token expiration, signature validation, revocation strategies, and secure token storage.

## **9. Summary**

Let's summarize the responsibilities of each component in `SecurityConfig.java`.

| Component                   | Responsibility                                      |
| --------------------------- | --------------------------------------------------- |
| `@Configuration`            | Defines Spring configuration                        |
| `@EnableWebSecurity`        | Enables Spring Security                             |
| `SecurityFilterChain`       | Configures HTTP security rules                      |
| `csrf().disable()`          | Disables CSRF protection                            |
| `httpBasic()`               | Enables HTTP Basic Authentication                   |
| `permitAll()`               | Allows public access                                |
| `authenticated()`           | Requires authentication                             |
| `STATELESS`                 | Disables session-based security context persistence |
| `BCryptPasswordEncoder`     | Hashes and verifies passwords                       |
| `UserDetailsService`        | Retrieves user information                          |
| `DaoAuthenticationProvider` | Authenticates database-backed users                 |
| `AuthenticationProvider`    | Supplies the authentication mechanism               |

### **Final takeaway**

The `SecurityConfig.java` file acts as the security gatekeeper of our E-Commerce REST API.

Every incoming HTTP request passes through Spring Security before reaching the controller. Spring Security determines whether the request is public, whether the supplied credentials are valid, and whether the authenticated user has the required permissions.

This separation ensures that security responsibilities are handled centrally rather than being repeated inside every controller.

## **10. Suggested Project Documentation Structure**

As your E-Commerce REST API grows, I recommend organizing your GitHub/GitLab Wiki into separate documentation pages:

**E-Commerce API – Wiki**

`01-Security-Configuration.md`

The SecurityConfig.java documentation covered in this page.

`02-User-Authentication.md`

Registration, login, UserDetailsService and AuthenticationProvider.

`03-Password-Hashing.md`

BCrypt, password encoding, matching and security practices.

`04-Role-Based-Authorization.md`

USER, ADMIN, authorities and endpoint restrictions.

`05-Spring-Security-Request-Lifecycle.md`

Security filters, authentication flow and SecurityContext.

**My recommendation:** Keep each wiki focused on one security responsibility. This will make your documentation easier for other developers to understand, maintain and extend as the E-Commerce API develops.