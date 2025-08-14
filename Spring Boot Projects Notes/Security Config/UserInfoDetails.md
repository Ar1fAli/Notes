```package com.article.hub.jwtService;

import java.util.Collection;
import java.util.List;

import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import com.article.hub.entity.UserInfo;

/**
 * UserInfoDetails
 */
public class UserInfoDetails implements UserDetails {
   
  private String name;
  private String password;
  private String status;
  private List <GrantedAuthority> authorities;

  public UserInfoDetails(UserInfo userInfo){
    name = userInfo.getEmail();
    password = userInfo.getPassword();
    status = userInfo.getStatus();
  }

  @Override
  public Collection<? extends GrantedAuthority> getAuthorities() {
      // TODO Auto-generated method stub
      return authorities;
  }

  @Override
  public String getPassword() {
      // TODO Auto-generated method stub
      return password;
  }

  @Override
  public String getUsername() {
      // TODO Auto-generated method stub
      return name;

  }

  @Override
  public boolean isEnabled() {
      // TODO Auto-generated method stub
      return false;
  }

  public String getStatus() {
      return status;
  }

  public void setStatus (String status ){
    this.status = status;
  }
  
}
```