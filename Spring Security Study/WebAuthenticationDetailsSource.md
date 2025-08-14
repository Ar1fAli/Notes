`WebAuthenticationDetailsSource` is a **Spring Security helper class** used to **create `WebAuthenticationDetails` objects** from an `HttpServletRequest`.

These details are usually **attached to an `Authentication` token**, like `UsernamePasswordAuthenticationToken`, to store **extra request-related information**, such as:

- IP address
    
- Session ID
    

---

## ✅ What does `WebAuthenticationDetailsSource` do?

It **extracts data from the HTTP request** (like IP, session ID) and creates a `WebAuthenticationDetails` object.

---

## 🔍 Usage

Usually used in **custom filters**, like JWT authentication filters.

### ✅ Example:

```java
Authentication authentication = new UsernamePasswordAuthenticationToken(
    userDetails,
    null,
    userDetails.getAuthorities()
);

// Build WebAuthenticationDetails from the request
authentication.setDetails(
    new WebAuthenticationDetailsSource().buildDetails(request)
);

SecurityContextHolder.getContext().setAuthentication(authentication);
```

---

## ✅ What is `WebAuthenticationDetails`?

This class holds additional details about the current web authentication request.

### It provides:

```java
WebAuthenticationDetails details = (WebAuthenticationDetails) authentication.getDetails();

details.getRemoteAddress(); // Client IP address
details.getSessionId();     // Session ID
```

---

## 🧠 Why is this useful?

Adding request details:

- Helps in logging/auditing
    
- Can be used to detect suspicious activity (e.g., IP mismatch)
    
- Helps track login sessions more precisely
    

---

## 🛠️ Typical Use in JWT Filter (Full Snippet):

```java
UsernamePasswordAuthenticationToken authToken =
    new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());

authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

SecurityContextHolder.getContext().setAuthentication(authToken);
```

---

## 🧠 Summary

|Component|Purpose|
|---|---|
|`WebAuthenticationDetailsSource`|Creates a `WebAuthenticationDetails` object from an HTTP request|
|`WebAuthenticationDetails`|Holds request-related data (IP, session)|
|`.setDetails()`|Attaches the details to the `Authentication` object|

---

Let me know if you'd like to see how to log user IP/session info using this in a real controller or log file.