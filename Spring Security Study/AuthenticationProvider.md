### 🔐 `AuthenticationProvider` in Spring Security

`AuthenticationProvider` is a **core interface** in Spring Security that is responsible for performing **authentication logic** (i.e., verifying username/password, checking credentials, etc.).

---

## 🧠 What is `AuthenticationProvider`?

It is the **strategy interface** used by Spring Security to **authenticate** a user. You can think of it as a **plug-in** that tells Spring how to authenticate users — by checking username/password, reading JWT tokens, etc.

---

## ✅ Interface Definition

```java
public interface AuthenticationProvider {
    Authentication authenticate(Authentication authentication) throws AuthenticationException;

    boolean supports(Class<?> authentication);
}
```

---

## 📌 Key Methods

|Method|Purpose|
|---|---|
|`authenticate(Authentication authentication)`|Called by Spring to perform actual authentication logic|
|`supports(Class<?> authentication)`|Tells Spring which type of `Authentication` object this provider supports (e.g., `UsernamePasswordAuthenticationToken`)|

---

## ✅ Example: Custom `AuthenticationProvider`

Here’s how you'd define a custom one that uses email and password:

```java
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {

    @Autowired
    private UserDetailsService userDetailsService;

    @Autowired
    private PasswordEncoder passwordEncoder;

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String email = authentication.getName();
        String rawPassword = authentication.getCredentials().toString();

        UserDetails userDetails = userDetailsService.loadUserByUsername(email);

        if (!passwordEncoder.matches(rawPassword, userDetails.getPassword())) {
            throw new BadCredentialsException("Invalid password");
        }

        return new UsernamePasswordAuthenticationToken(
            userDetails,
            null,
            userDetails.getAuthorities()
        );
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class.isAssignableFrom(authentication);
    }
}
```

---

## 🔁 How It Works with Spring Security

1. User submits login request (form or API).
    
2. Spring Security builds an `Authentication` object with username/password.
    
3. Spring calls your `AuthenticationProvider.authenticate()`.
    
4. If successful, it returns an `Authentication` object with roles.
    
5. The user is authenticated and stored in `SecurityContextHolder`.
    

---

## ✅ When to Implement Custom `AuthenticationProvider`

Use it when:

- You want **custom login logic** (e.g., OTP, email-based login)
    
- You're integrating with an **external system** (like LDAP, database, or third-party API)
    
- You’re **not using default `DaoAuthenticationProvider`** and need full control
    

---

## ✅ Default Implementation

Spring provides a built-in provider:

```java
DaoAuthenticationProvider
```

Which does:

- Username/password verification
    
- Uses `UserDetailsService`
    
- Uses `PasswordEncoder`
    

---

## 🧠 Summary

|Concept|Description|
|---|---|
|`AuthenticationProvider`|Interface that performs custom authentication|
|`authenticate()`|Validates the credentials and returns `Authentication` object|
|`supports()`|Tells Spring what type of auth token this provider supports|
|Common use|Login with username/password, OTP, external APIs|

---

Would you like help writing a JWT-based `AuthenticationProvider` as well?