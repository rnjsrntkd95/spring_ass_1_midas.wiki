## 리팩토링 계획 사항
1. ~~@Requiredargsconstructor 생성자 인젝션~~
2. @NoArgsConstructor(access = AccessLevel.PROTECTED) 생성자 제한
3. ~~관련 메소드들(생성, 수정 등...)을 엔티티or DTO 안에 메소드로 넣는 이유(응집성, 수정 시 편함, 도메인 모델 패턴)~~
4. ~~검색 동적쿼리 -> querydsl~~
5. ~~엔티티 반환 값 Optional getOrElse();~~
6. ~~application.properties -> yml 변경 해보기~~
7. ~~필드 주입 , 생성자 주입 등 차이 비교 및 변경~~
8. ~~커스텀 UserDetails 구현하기~~
9. 커스텀 에러 핸들러
## 추가 학습 주제
- ~~빌더 패턴 직접 구현해보기~~
- ~~권한 Enum과 Principal~~
- 리플렉션
- java8 스트림

- ~~principal에 데이터 필드 추가하기 (like.nickname)~~
- ~~Role, Authority 차이점~~

