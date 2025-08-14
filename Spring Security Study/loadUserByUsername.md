`userDetailsService.loadUserByUsername(email)` is a **core method** in Spring Security that is used to **load user details (like password and roles)** from a data source (usually a database) based on the **username or email**.

---

## ✅ Purpose:

This method is typically called **during the authentication process** to:

- **Verify** if the user exists,
    
- **Load user data** (e.g., hashed password, roles),
    
- And return it as a **`UserDetails`** object.
    

---

## 🧱 Full Signature:

```java
UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
```

Although it's called `loadUserByUsername`, the `username` **can be an email** if your application is designed that way.

---

## ✅ Example Use Case:

When someone logs in with their email and password:

1. The username (email) is passed to `loadUserByUsername(email)`
    
2. This method queries the database for a user with that email
    
3. Returns a `UserDetails` object (which Spring uses to check password and roles)
    

---

## ✅ Typical Implementation

You create a custom class that implements `UserDetailsService`:

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        User user = userRepository.findByEmail(email)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        return new org.springframework.security.core.userdetails.User(
            user.getEmail(),
            user.getPassword(),
            getAuthorities(user) // roles/authorities
        );
    }

    private Collection<? extends GrantedAuthority> getAuthorities(User user) {
        return user.getRoles().stream()
            .map(role -> new SimpleGrantedAuthority(role.getName()))
            .collect(Collectors.toList());
    }
}
```

---

## 🔐 When is `loadUserByUsername()` called?

It’s used internally by **Spring Security** during login, such as in:

- **Form-based login**
    
- **Basic Auth**
    
- **JWT filters** (if you implement one)
    

---

## 🔁 Example in JWT filter

```java
String email = jwtUtil.extractUsername(token); // extract email from token

UserDetails userDetails = userDetailsService.loadUserByUsername(email);

// Create Authentication and set in context
UsernamePasswordAuthenticationToken authToken =
    new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());

SecurityContextHolder.getContext().setAuthentication(authToken);
```

---

## 🚫 Common Errors

|Error|Cause|
|---|---|
|`UsernameNotFoundException`|User with the given email/username doesn’t exist|
|`NullPointerException`|Repository returns null or not properly autowired|
|Password always invalid|Hashed password not properly saved or password encoder mismatch|

---

Let me know if you want a full working example with JWT + `loadUserByUsername()` integration.