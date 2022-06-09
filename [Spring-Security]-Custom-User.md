# [Spring Security] Custom User

- 기존에는 시큐리티의 UserDetails를 상속한 User를 빌더를 사용해 생성 후 반환했다.

```jsx
// UserService
@Override
public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
    User user = userRepository.findByUseridWithRoles(username)
            .orElseThrow(() -> {
                throw new IllegalStateException("Not Found User");
            });

    return org.springframework.security.core.userdetails.User.builder()
            .username(user.getUserid())
            .password(user.getPassword())
            .roles(user.getRoleNames())
            .build();
}
```

- But, 인증된 유저의 정보를 갖고오는 것이 한정적이다. (username, password, authority). nickname 등 추가 정보 필요 시 조회 로직이 필요하게 된다.

- UserDetails를 상속한 시큐리티의 User를 상속하는 UserAdapter 클래스를 생성해서 기존의 UserDetails 정보와 함께 직접 구현한 User의 필드와 메소드를 갖도록 한다.

```jsx
// UserAdapter
@Getter
public class UserAdapter extends org.springframework.security.core.userdetails.User {

    private User user;

    public UserAdapter(User user) {
        super(
                user.getUserid(),
                user.getPassword(),
                user.getRoles().stream()
                        .map((role -> "ROLE_" + role.getRole().name()))
                        .map(SimpleGrantedAuthority::new)
                        .collect(Collectors.toList())
        );
        this.user = user;
    }
}
```

```jsx
// UserService
@Override
public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
    User user = userRepository.findByUseridWithRoles(username)
            .orElseThrow(() -> new IllegalStateException("Not Found User"));
    return new UserAdapter(user);
}
```

- `@AuthenticationPrincipal` 애노테이션을 사용하면 UserAdapter.getUser(); 로직 중복을 편하게 하기 위해 애노테이션을 작성한다.

```jsx
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.PARAMETER)
@AuthenticationPrincipal(expression = "#this == 'anonymousUser' ? null : user")
public @interface CurrentUser {
}
```