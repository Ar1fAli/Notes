`UsernamePasswordAuthenticationToken` is a **core class in Spring Security** used to represent an **authentication request** or an **authenticated user**.

It is the **most commonly used implementation of `Authentication` interface** and is used both for:

- 🔐 **Login requests** (unauthenticated state),
    
- ✅ **Authenticated users** (after successful login).
    

---

## 🔍 Basic Purpose

```java
public class UsernamePasswordAuthenticationToken extends AbstractAuthenticationToken {
    private final Object principal;
    private Object credentials;
}
```

It holds:

- `principal`: Usually the **username** or **UserDetails** object
    
- `credentials`: The **password**
    
- `authorities`: The user's roles/permissions
    

---

## ✅ Two Main Usages

### 1. 🔓 **Before authentication (Login request)**

Used when someone tries to log in (no roles assigned yet):

```java
Authentication authRequest = new UsernamePasswordAuthenticationToken(
    email,                      // principal (e.g., email or username)
    rawPassword                 // credentials
);
```

This object is passed to the `AuthenticationManager` to authenticate the user.

---

### 2. 🔐 **After successful authentication**

Used when authentication is successful (user is verified), and now we build an **authenticated token** with user roles:

```java
UserDetails userDetails = userDetailsService.loadUserByUsername(email);

Authentication authToken = new UsernamePasswordAuthenticationToken(
    userDetails,                    // principal (full user info)
    null,                           // no password needed now
    userDetails.getAuthorities()   // roles/permissions
);
SecurityContextHolder.getContext().setAuthentication(authToken);
```

This token is now marked as `authenticated = true`.

---

## 🔁 Real JWT-Based Example

In a JWT filter:

```java
String email = jwtUtil.extractUsername(jwtToken);

UserDetails userDetails = userDetailsService.loadUserByUsername(email);

UsernamePasswordAuthenticationToken authToken =
    new UsernamePasswordAuthenticationToken(
        userDetails,
        null,
        userDetails.getAuthorities()
    );

SecurityContextHolder.getContext().setAuthentication(authToken);
```

---

## 🔐 Is it authenticated?

Spring checks if it's authenticated via:

```java
authToken.isAuthenticated(); // returns true or false
```

---

## 💡 Why `null` for password after login?

Because after verifying the credentials, Spring Security **no longer needs the raw password**. Setting it to `null` helps avoid accidental logging or leaking of sensitive info.

---

## 🧠 Summary

|Stage|Usage|
|---|---|
|Before login|`new UsernamePasswordAuthenticationToken(username, password)`|
|After login|`new UsernamePasswordAuthenticationToken(userDetails, null, authorities)`|
|Used in|Custom authentication filters, JWT filters, manual authentication setup|

---

Let me know if you want to see how to manually authenticate a user using this class without using form login (e.g., from an API endpoint).