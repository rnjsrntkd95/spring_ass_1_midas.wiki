# 의존관계 주입 (Dependency Injection)

## 1. 생성자 주입

- 의존관계 설정이 되지 않으면 객체생성 불가 -> 컴파일 타임에 인지 가능, NPE 방지
- 의존성 주입이 필요한 필드를 final 로 선언가능 -> Immutable
- (스프링에서) 순환참조 감지가능 -> 순환참조시 앱구동 실패
- 테스트 코드 작성 용이

```jsx
private SocialRepository socialRepository;

@Autowired
public SocialService(SocialRepository socialRepository) {
    this.socialRepository = socialRepository;
}
```

```jsx
@RequiredArgsConstructor
public class SocialService {
		private final SocialRepository socialRepository;
		private final UserRepository userRepository;
}
```

## 2. Setter 주입

```jsx
private SocialRepository socialRepository;

@Autowired
public void setSocialRepository(SocialRepository socialRepository) {
    this.socialRepository = socialRepository;
}
```

## 3. 필드 주입 `@Autowired`

- 편함

```jsx
@Autowired
private SocialRepository socialRepository;
```