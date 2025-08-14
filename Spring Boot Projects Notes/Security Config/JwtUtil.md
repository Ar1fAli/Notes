```package com.article.hub.jwtService;

import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

import javax.crypto.SecretKey;

import org.springframework.stereotype.Component;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;


import org.springframework.security.core.userdetails.UserDetails;

/**
 * JwtService
 */
@Component
public class JwtService {

    @Value("${jwt.secret-key}")
    private String secretKey;

    @Value("${jwt.expiration-time}")
    private long jwtExpiration;

  public static final String SECRET = "g0VuoB/lRGtzQGct0FV+x42BfwQtgnHY9VIxhcHfyGVN+QYUAJCvZRgArgSWO4Xe";



  public String generateToken (String userName){
    Map<String, Object> claims  = new HashMap<>();
    return CreateToken(claims, userName);
  }

  private String CreateToken (Map<String , Object> claims, String userName){
    return Jwts.builder()
    .claims(claims )
    .subject(userName )
      .issuedAt(new Date(System.currentTimeMillis()))
.expiration(new Date(System.currentTimeMillis() + 1000 * 60 * 120))
    .signWith(getSignKey()) 
    .compact();

  }

  public Boolean validateToken(String token, UserDetails userDetails) {
    final String username = extractUsername(token);
    return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));

  }

  private Boolean isTokenExpired(String token) {
    return extractExpiration(token).before(new Date());
  }

  public String extractUsername(String token) {
    return extractClaim(token, Claims::getSubject);
  }

  public Date extractExpiration(String token) {
    return extractClaim(token, Claims::getExpiration);
  }

  public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
    final Claims claims = extractAllClaims(token);
    return claimsResolver.apply(claims);
  }

  private SecretKey getSignKey() {
SecretKey key = Keys.hmacShaKeyFor(Decoders.BASE64.decode(SECRET));
    return key;

  }

  private Claims extractAllClaims(String token){
               return Jwts.parser()
                .verifyWith(getSignKey())
                .build()
                .parseSignedClaims(token)
                .getPayload();
  }

}
```