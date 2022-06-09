# Builder Pattern

### Q1. `@AllArgsConstructor` 가 필요한 이유는?

### Q2. 빌더 패턴으로 객체 생성 시 지정하지 않은 변수는 null로 저장되는 이유는?

- A1, A2. 객체를 생성하는 `.build()` 시에 빌더 객체의 값들을 해당 객체 생성 시 모두 전달하기 때문에

### Q3. 불변 객체 생성이 목적인 이유는 무엇일까?

- 기본 생성자를 제한하고, `@Setter`를 구현하지 않는다. Builder는 생성할 때마다 모든 변수 값들을 변경한다.

# 직접 구현한 Builder 코드

```jsx
package com.epkorea.backoffice.entity;

import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import org.hibernate.annotations.DynamicInsert;

import javax.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "user_logs")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@DynamicInsert
public class UserLog {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long lid;

    private String userid;

    private String ip;

    private String sessionId;

    private boolean isLogin = false;

    @Column(name = "login_date")
    private LocalDateTime loginDate;

    public static UserLog createUserLog(String userid, String ip, String sessionId, boolean isLogin) {
        return UserLog.builder()
                .userid(userid)
                .ip(ip)
                .sessionId(sessionId)
                .isLogin(isLogin)
                .build();
    }

    public static UserLogBuilder builder() {
        return new UserLogBuilder();
    }

    public UserLog(Long lid, String userid, String ip, String sessionId, boolean isLogin, LocalDateTime loginDate) {
        this.lid = lid;
        this.userid = userid;
        this.ip = ip;
        this.sessionId = sessionId;
        this.isLogin = isLogin;
        this.loginDate = loginDate;
    }

    public static class UserLogBuilder {

        private Long lid;
        private String userid;
        private String ip;
        private String sessionId;
        private boolean isLogin;
        private LocalDateTime loginDate;

        public UserLogBuilder lid(Long lid) {
            this.lid = lid;
            return this;
        }

        public UserLogBuilder userid(String userid) {
            this.userid = userid;
            return this;
        }

        public UserLogBuilder ip(String ip) {
            this.ip = ip;
            return this;
        }

        public UserLogBuilder sessionId(String sessionId) {
            this.sessionId = sessionId;
            return this;
        }

        public UserLogBuilder isLogin(boolean isLogin) {
            this.isLogin = isLogin;
            return this;
        }

        public UserLogBuilder loginDate(LocalDateTime loginDate) {
            this.loginDate = loginDate;
            return this;
        }

        public UserLog build() {
            return new UserLog(lid, userid, ip, sessionId, isLogin, loginDate);
        }
    }
}
```

## Q4. Entity는 Builder와 어울리는가?

- Insert 시에는 새로운 객체를 생성하고 반영하기 때문에 괜찮다.
- Update 시에는 특정 엔티티 객체를 가져와서 필드값을 변경 후 save() 한다.
- Setter를 사용하지 않지만 비슷한 역할을 하는 메소드를 의미 있는 네이밍으로 생성하여 변환 후 save().
- 즉, JPA 영속성 엔티티를 사용해서 UPDATE를 하게 된다면 Builder가 의미 없음.
- 아…UPDATE 시에 조회한 영속성 엔티티를 직접 변경하는 것이 아닌 Builder로 새로운 준영속 엔티티를 생성 후 save() 한다면 괜찮다. (더티 체킹이 안되므로  주의)

```jsx
@Transactional
public Long joinUser(UserJoinDto.Request userJoinDto) {
    validateDuplicateUser(userJoinDto.getUserid());

    User user = User.builder()
            .userid(userJoinDto.getUserid())
            .name(userJoinDto.getName())
            .password(userJoinDto.getPwd())
            .team(userJoinDto.getTeam())
            .phone(userJoinDto.getPhone())
            .build();
    user.encodePassword(passwordEncoder);

    List<Role> roles = Role.createRoles(user, userJoinDto.getRoles());
    user.addRoles(roles);
    user = userRepository.save(user);

    return user.getUid();
}
```

 

## Q5. 빌더로 필드값들을 선언하고  값을 변경하는 메소드를 호출한다. Builder의 불변성을 잘 살리지 못하지 않았나?

- User를 생성하는 메소드를 Entity 클래스 안에 넣으면서 한번에 생성할 수 있도록 변경한다.
- User가 생성된 다음 roles를 채워 넣어야 하는데 mapped by로 주인객체가 아니기 때문에 영속성에 영향을 주지 않는다.

```jsx
// UserService
...
@Transactional
    public Long joinUser(UserJoinRq userJoinRq) {
        validateDuplicateUser(userJoinRq.getUserid());
        User user = userJoinRq.toEntity(passwordEncoder);
        Role.createRoles(user, userJoinRq.getRoles());

        return userRepository.save(user).getUid();
    }
```

```jsx
// Role Entity
...
public static List<Role> createRoles(User user, List<RoleEnum> roleEnums) {
        List<Role> roles = roleEnums.stream().map((role) -> Role.builder()
                .role(role)
                .user(user)
                .build()).collect(Collectors.toList());
        user.addRoles(roles);

        return roles;
    }
```