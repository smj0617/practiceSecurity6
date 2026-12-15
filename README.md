# practiceSecurity6 스프링부트 인증·인가 (113~122강)

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 시작점: [practiceSecurity5](https://github.com/smj0617/practiceSecurity5)의 `015` 커밋 상태 (76~112강 결과)

## 실행 방법

```powershell
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)

## 진행 방식

강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 커밋 메시지는 `002: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다.
코드가 없는 강의는 커밋하지 않고 짧은 메모만 남깁니다.
커밋마다 무엇을 했는지와 결과 화면을 남깁니다. API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 커밋 변경점을 캡처합니다(`docs/images/`).

## 커밋 002: 우리 방식으로 인증에 성공하면 그 사실을 시큐리티에 알린다 (113~114강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 인증된 `member`로 시큐리티용 `User`(`UserDetails`)와 `Authentication`을 만들어 `SecurityContextHolder`에 저장. import 5줄 |

113강은 코드가 없는 개념 강의라 아래에 메모로 남겼습니다.

### 113강 메모: `UsernamePasswordAuthenticationFilter` 앞에 커스텀 필터를 두는 이유 (코드 커밋 없음)

커밋 001의 `SecurityConfig`는 `addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`로 우리 필터를 시큐리티 기본 인증 필터 **앞에** 끼워 넣었습니다. 그 이유입니다.

| 순서 | 시큐리티 기본 작동 방식 | 우리가 원하는 작동 방식 |
|---|---|---|
| 1 | 사용자 요청 | 사용자 요청 |
| 2 | — | **`CustomAuthenticationFilter`**: 우리 방식(`apiKey`, `accessToken`)으로 인증하고, 그 결과를 시큐리티가 이해하는 모양으로 바꿔 저장 |
| 3 | `UsernamePasswordAuthenticationFilter`: 인증 | `UsernamePasswordAuthenticationFilter`: 이미 인증됐으면 할 일 없음 |
| 4 | `FilterSecurityInterceptor`(지금 이름은 `AuthorizationFilter`): 인가 | 인가 |
| 5 | 컨트롤러 액션 메서드 | 컨트롤러 액션 메서드 |

- `UsernamePasswordAuthenticationFilter`는 폼 로그인(`username`, `password`를 POST로 보내는 방식)용 필터라서 우리 `apiKey`·`accessToken`을 모릅니다. 우리 입장에서는 작동할 일이 없는 필터입니다.
- 인가(4번)는 시큐리티에게 맡기고 싶습니다. 그런데 인가는 "누구인지"를 알아야 할 수 있으므로, 그보다 앞에서 우리 필터가 인증을 끝내고 **결과를 시큐리티에 넘겨 줘야** 합니다. 커밋 015(practiceSecurity5)까지는 인증만 하고 넘기지 않았고, 이 커밋에서 넘깁니다.

### 왜 바꾸나 (114강)

- 시큐리티는 우리의 `Member` 클래스를 모릅니다. 우리 필터가 `apiKey`·`accessToken`으로 "이 요청은 `user1`이 보냈다"를 알아내도, 시큐리티 입장에서는 여전히 "로그인 안 한 요청"입니다.
- 그래서 시큐리티가 알아듣는 객체(`UserDetails`, `Authentication`)로 바꿔서, 시큐리티가 보는 곳(`SecurityContext`)에 **직접** 넣어 줘야 합니다.
- 처음부터 시큐리티 방식(폼 로그인 + 세션)으로 로그인했다면 시큐리티가 알아서 해 주는 일입니다. JWT·`apiKey`라는 우리 방식을 쓰기 때문에 손으로 하는 것입니다.

**`SecurityContext`란**

- "지금 이 요청을 보낸 사람이 누구인지"를 적어 두는 **요청 전용 메모장**입니다. 학교 정문에서 신분증을 보여 주면 경비원이 "2학년 3반 김철수"라고 적어 두는 노트에 비유할 수 있습니다.
- 생명주기
  1. 요청이 들어오면: 비어 있음(누군지 모름)
  2. 인증 단계: 신분증(토큰, `apiKey`)을 확인하고 "이 사람은 `user1`"이라고 기록 ← 이 커밋이 하는 일
  3. 인가 단계: 기록을 보고 "이 사람이 이 기능을 써도 되는지" 판단 ← 119강 이후
  4. 요청이 끝나면: 깨끗이 비움. 다음 요청은 처음부터
- 요청마다 따로 관리되므로(내부적으로 요청을 처리하는 스레드별 저장소 `ThreadLocal`을 씁니다) 여러 사람이 동시에 요청해도 정보가 섞이지 않습니다.

### 코드 상세 설명

> 줄 번호는 002 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`**: import

전 (001):

```java
12  import lombok.RequiredArgsConstructor;
13  import org.springframework.stereotype.Component;
```

후 (002):

```java
12  import lombok.RequiredArgsConstructor;
13  import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
14  import org.springframework.security.core.Authentication;
15  import org.springframework.security.core.context.SecurityContextHolder;
16  import org.springframework.security.core.userdetails.User;
17  import org.springframework.security.core.userdetails.UserDetails;
18  import org.springframework.stereotype.Component;
```

- **[13]** `UsernamePasswordAuthenticationToken`: "인증된 사용자"를 담는 `Authentication`의 구현 클래스입니다. 이름에 `UsernamePassword`가 붙어 있지만 폼 로그인 전용이 아니라, 사용자 정보와 권한을 담는 가장 흔한 그릇으로 씁니다.
- **[14]** `Authentication`: 시큐리티가 "이 요청의 인증 정보"로 이해하는 인터페이스입니다.
- **[15]** `SecurityContextHolder`: 현재 요청의 `SecurityContext`를 꺼내 주는 클래스입니다.
- **[16]** `User`: 시큐리티가 기본으로 제공하는 사용자 클래스(`UserDetails` 구현체)입니다. 우리 `Member`와는 다른 클래스입니다.
- **[17]** `UserDetails`: 시큐리티가 "사용자"로 이해하는 인터페이스입니다(`getUsername()`, `getPassword()`, `getAuthorities()` 등).
- `List`는 이미 import되어 있어 추가하지 않았습니다.

**`CustomAuthenticationFilter.java`**: 인증 결과 저장

전 (001):

```java
109          if (isAccessTokenExists && !isAccessTokenValid) {
110              String actorAccessToken = memberService.genAccessToken(member);
111
112              rq.setCookie("accessToken", actorAccessToken);
113              rq.setHeader("Authorization", actorAccessToken);
114          }
115
116          filterChain.doFilter(request, response);
117      }
118  }
```

후 (002):

```java
114          if (isAccessTokenExists && !isAccessTokenValid) {
115              String actorAccessToken = memberService.genAccessToken(member);
116
117              rq.setCookie("accessToken", actorAccessToken);
118              rq.setHeader("Authorization", actorAccessToken);
119          }
120
121          UserDetails user = new User(
122                  member.getUsername(),
123                  "",
124                  List.of()
125          );
126
127          Authentication authentication = new UsernamePasswordAuthenticationToken(
128                  user,
129                  user.getPassword(),
130                  user.getAuthorities()
131          );
132
133          // 이 시점 이후부터는 시큐리티가 이 요청을 인증된 사용자의 요청이다.
134          SecurityContextHolder
135                  .getContext()
136                  .setAuthentication(authentication);
137
138          filterChain.doFilter(request, response);
139      }
140  }
```

- **[114~119]** 그대로입니다(import 5줄 때문에 5줄 밀림). 여기까지 오면 `member`는 반드시 인증된 회원입니다. 인증 정보가 없으면 위에서 이미 `return`했고, `apiKey`가 틀리면 `401-3` 예외로 끝났기 때문입니다.
- **[121]** 우리 `Member`를 시큐리티가 아는 `User`로 바꿉니다. 변수 타입은 인터페이스인 `UserDetails`로 받았습니다.
- **[122]** 첫 번째 인자는 `username`입니다. 시큐리티의 `User`에는 `id`나 `name`을 넣을 자리가 없어서 `username`만 넘깁니다(115강에서 해결).
- **[123]** 두 번째 인자는 비밀번호입니다. 빈 문자열을 넣었습니다. 인증은 이미 우리가 끝냈으므로 시큐리티가 비밀번호를 비교할 일이 없습니다(116강 메모 참고). `null`은 `User` 생성자가 허용하지 않아서 `""`를 씁니다.
- **[124]** 세 번째 인자는 권한 목록입니다. 아직은 빈 목록이고, 118강에서 관리자면 `ROLE_ADMIN`을 넣습니다.
- **[127]** 시큐리티가 `SecurityContext`에 넣는 단위인 `Authentication`을 만듭니다.
- **[128]** 첫 번째 인자 `principal`(이 요청의 주인)입니다. 방금 만든 `user`를 넣습니다. 나중에 컨트롤러 등에서 꺼내 쓰는 것이 이 값입니다.
- **[129]** 두 번째 인자 `credentials`(자격 증명, 보통 비밀번호)입니다. `user`의 비밀번호(빈 문자열)를 그대로 넣습니다.
- **[130]** 세 번째 인자 권한 목록입니다. **권한을 넘기는 이 3개짜리 생성자를 쓰면 "인증 완료"(`isAuthenticated() == true`) 상태로 만들어집니다.** 2개짜리 생성자는 "아직 인증 전" 상태라 이 용도로 쓰면 안 됩니다.
- **[133]** 주석 그대로, 아래 줄 이후부터 시큐리티는 이 요청을 "인증된 사용자의 요청"으로 봅니다.
- **[134~136]** 현재 요청의 `SecurityContext`를 꺼내(`getContext()`) 인증 정보를 기록합니다(`setAuthentication`). 위 비유의 "경비원이 노트에 적는" 줄입니다.
- **[138]** 그대로입니다. 기록을 마친 요청을 다음 필터로 넘깁니다. 뒤의 `UsernamePasswordAuthenticationFilter`·인가 필터는 이제 이 기록을 볼 수 있습니다.
- 지금 `SecurityConfig`는 모든 요청을 `permitAll()`하므로 이 기록을 실제로 쓰는 곳은 아직 없습니다. 쓰기 시작하는 것은 119강부터입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 시큐리티에 기록만 할 뿐 아무도 그 기록으로 판단하지 않으므로 동작은 바뀌지 않습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![002 diff](docs/images/002-diff.png)

### 확인 질문과 답

- Q. 비밀번호를 `""`로 넣었는데, 시큐리티가 이걸로 로그인을 시켜 주는 건가요?
  - A. 아닙니다. 시큐리티는 여기서 아무것도 확인하지 않습니다. 확인(인증)은 바로 위에서 우리가 `accessToken`·`apiKey`로 이미 끝냈고, 이 코드는 그 **결과**를 시큐리티가 읽을 수 있는 모양으로 옮겨 적는 것뿐입니다.
- Q. 인증 정보 없이 온 요청(로그인 안 한 요청)은 `SecurityContext`가 어떻게 되나요?
  - A. 위쪽의 "둘 다 없으면 `filterChain.doFilter` 후 `return`"에 걸려 [121~136]까지 내려오지 않습니다. 그래서 `SecurityContext`는 비어 있고, 시큐리티는 이 요청을 "익명 사용자"로 봅니다.
- Q. 사용자 A의 요청을 처리하는 도중에 사용자 B의 요청이 오면, B가 A로 인식될 수 있나요?
  - A. 없습니다. `SecurityContext`는 요청(스레드)마다 따로 있고, 요청이 끝나면 비워집니다.
