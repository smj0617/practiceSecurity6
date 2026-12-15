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

## 커밋 003: 시큐리티의 `User`에는 `id`·`name` 자리가 없어서 `SecurityUser`를 만든다 (115~117강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityUser.java` | 새 파일. 시큐리티의 `User`를 상속하고 `id`, `name` 필드를 더한 클래스 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `new User(…)` → `new SecurityUser(…)`. 회원의 `id`, `name`도 함께 넘김. `User` import 1줄 삭제 |

116강과 117강은 코드가 없는 개념 강의라 아래에 메모로 남겼습니다.

### 왜 바꾸나 (115강)

- 커밋 002에서 `SecurityContext`에 넣은 것은 시큐리티의 기본 `User`입니다. 이 클래스가 담을 수 있는 것은 `username`, `password`, 권한 목록뿐입니다.
- 그런데 우리 서비스에서 "지금 요청한 사람"에 대해 가장 자주 필요한 값은 **회원 번호(`id`)** 와 **이름(`name`)** 입니다. 글을 쓸 때 작성자를 정하는 것도 `id`입니다.
- `User`에 넣을 자리가 없으면, 나중에 `SecurityContext`에서 꺼냈을 때 `username`만 알 수 있어서 `id`를 알려면 DB를 다시 조회해야 합니다. 액세스 토큰으로 DB 조회를 없앤 의미(practiceSecurity5 커밋 002)가 사라집니다.
- 그래서 `User`를 상속해 `id`와 `name`을 더한 우리만의 클래스 `SecurityUser`를 만듭니다. 상속했으므로 시큐리티 입장에서는 여전히 `UserDetails`이고, 우리 입장에서는 `id`와 `name`까지 꺼낼 수 있는 객체입니다.
- 이 값을 실제로 꺼내 쓰는 것은 123강(`Rq.getActor()`가 `SecurityContext`에서 회원을 복원)이고, 지금은 담아 두기만 합니다.

### 116강 메모: JWT 방식에서는 시큐리티의 "인가"만 쓴다 (코드 커밋 없음)

아래 코드를 보고 "비밀번호가 빈 문자열인데 시큐리티가 어떻게 인증하지?"라고 생각할 수 있지만, 오해입니다.

```java
UserDetails user = new SecurityUser(
        member.getId(),
        member.getUsername(),
        member.getName(),
        List.of()
);
```

- 애초에 인증을 시큐리티가 하지 않습니다. 인증(신원 확인)은 **우리가 우리 방식으로**(`apiKey`, `accessToken`) 합니다.
- 위의 `user`는 시큐리티가 인증하려고 필요한 것이 아닙니다. 이미 인증된 `Member`를 **시큐리티가 이해하는 모양으로 바꾼 것**일 뿐입니다.
- 반대로 인가(이 사람이 이 주소에 들어가도 되는가)는 우리 방식이 아니라 **시큐리티 방식**을 따릅니다(119강부터).
- 강의 원문의 코드는 비밀번호 `""`를 인자로 넘기는 5개짜리 생성자입니다. 참고 코드와 이 저장소는 비밀번호를 `SecurityUser` 생성자 안에서 `""`로 고정해서 인자가 4개입니다. 의미는 같습니다.

| 기능 | 누가 하나 | 어디서 |
|---|---|---|
| 인증: 이 요청을 보낸 사람이 누구인가 | 우리 | `CustomAuthenticationFilter`의 `accessToken`·`apiKey` 확인 |
| 인증 결과 전달 | 우리 | `SecurityUser` → `Authentication` → `SecurityContext` |
| 인가: 이 주소에 들어가도 되는가 | 시큐리티 | `SecurityConfig`의 `authorizeHttpRequests` |

### 117강 메모: 시큐리티가 말하는 인증·인가·로그인 (코드 커밋 없음)

| 용어 | 뜻 | 질문으로 바꾸면 |
|---|---|---|
| 인증 | **매 요청마다** 요청에 담긴 인증 정보가 유효한지 확인하고, 그 정보로 요청을 보낸 사람이 누구인지 알아내는 일 | "이 요청을 보낸 너는 누구니?" |
| 인가 | **매 요청마다** 인증이 끝난 뒤, 그 사용자가 지금 주소(URL)에 접근할 권한이 있는지 확인하는 일 | "네가 누구인지는 알겠고, 네 권한으로 거기 갈 수 있니?" |
| 로그인 | 클라이언트가 `username`, `password`를 서버에 보내 **인증 정보**(`apiKey`, `accessToken`)를 받아 오는 일 | "신분증을 발급해 주세요" |

- 인증과 로그인은 다릅니다. 로그인은 처음 한 번 신분증을 받는 일이고, 인증은 그 뒤 **모든 요청마다** 신분증을 확인하는 일입니다.
- "글 수정은 작성자만 할 수 있다"도 넓은 의미의 인가이지만, 시큐리티가 말하는 인가는 아닙니다. 시큐리티의 인가는 **주소(액션 메서드)에 들어갈 수 있는지**만 봅니다. 작성자 확인처럼 데이터에 따라 달라지는 검사는 지금처럼 우리 코드(`post.checkActorCanModify(actor)`)가 계속 합니다.

### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 파일 기준입니다.

**`SecurityUser.java`** (새 파일)

- 왜 추가했나: 시큐리티의 `User`는 `username`, 비밀번호, 권한만 담습니다. 이 파일이 없으면 `SecurityContext`에서 꺼낸 정보로는 회원 번호를 알 수 없어서, 컨트롤러가 `username`으로 DB를 다시 조회해야 합니다.
- 왜 `Member`에 `UserDetails`를 구현하지 않고 클래스를 따로 만들었나: `Member`는 DB 테이블과 연결된 엔티티입니다. 여기에 시큐리티 인터페이스를 얹으면 도메인 코드가 시큐리티에 묶입니다. 시큐리티와 맞닿는 부분을 `global.security` 안의 작은 클래스 하나로 모아 두려는 것입니다.

```java
 1  package com.back.global.security;
 2
 3  import lombok.Getter;
 4  import org.springframework.security.core.GrantedAuthority;
 5  import org.springframework.security.core.userdetails.User;
 6
 7  import java.util.Collection;
 8
 9  @Getter
10  public class SecurityUser extends User {
11      private final int id;
12      private final String name;
13
14      public SecurityUser(
15              int id,
16              String username,
17              String name,
18              Collection<? extends GrantedAuthority> authorities
19      ) {
20          super(username, "", authorities); // 우리의 시나리오(REST API)에서는 이 객체의 비밀번호 필드를 활용할 일이 없다.
21          this.id = id;
22          this.name = name;
23      }
24  }
```

- **[1]** 필터, 설정과 같은 `global.security` 패키지에 둡니다. 시큐리티와 우리 코드를 잇는 클래스이기 때문입니다.
- **[3]** `@Getter`(롬복)의 import입니다. [9]에서 쓰기 때문에 필요합니다.
- **[4]** `GrantedAuthority`: 시큐리티에서 "권한 하나"를 나타내는 인터페이스입니다(예: `ROLE_ADMIN`). 생성자 인자 [18]의 타입으로 쓰기 때문에 필요합니다.
- **[5]** 상속할 시큐리티의 `User`입니다. [10]의 `extends User` 때문에 필요합니다. 커밋 002에서는 필터가 이 클래스를 import했는데, 이제 `User`를 직접 아는 곳이 이 파일로 옮겨 왔습니다.
- **[7]** 권한 목록의 타입 `Collection`입니다. `List`가 아닌 이유는 부모 `User`의 생성자가 `Collection`을 받기 때문입니다. `List`로 좁히면 `Set`으로 권한을 넘기는 코드를 막게 됩니다.
- **[9]** `getId()`, `getName()`을 만들어 줍니다. 이것이 없으면 [11~12]에 값을 담아도 밖에서 꺼낼 방법이 없습니다. `getUsername()`, `getAuthorities()`는 부모 `User`에 이미 있어서 따로 만들지 않습니다.
- **[10]** `User`를 상속합니다. `User`가 `UserDetails`를 구현하고 있으므로 `SecurityUser`도 `UserDetails`입니다. 그래서 시큐리티가 요구하는 자리에 그대로 넣을 수 있습니다.
- **[11~12]** `User`에 없어서 더한 두 필드입니다. 만든 뒤 바뀔 일이 없어서 `final`입니다. `id`는 `Member`의 `id`와 같은 `int`입니다.
- **[14~19]** 생성자입니다. 받는 값은 `id`, `username`, `name`, 권한 목록 네 가지이고 **비밀번호는 받지 않습니다**.
  - **[18]** `Collection<? extends GrantedAuthority>`는 "`GrantedAuthority`이거나 그 자식 타입의 묶음"이라는 뜻입니다. 부모 `User`의 생성자가 받는 타입과 똑같이 맞춘 것입니다.
- **[20]** 부모(`User`) 생성자를 부릅니다. 비밀번호 자리에 `""`를 고정으로 넣습니다. 주석대로 REST API에서는 이 객체의 비밀번호를 쓸 일이 없기 때문입니다. `User`는 비밀번호로 `null`을 받지 않아서 빈 문자열을 씁니다. 커밋 002에서 필터가 넘기던 `""`가 이 안으로 들어온 셈입니다.
- **[21~22]** 더한 두 필드를 채웁니다. `final` 필드라서 생성자에서 반드시 한 번 넣어야 하고, 넣지 않으면 컴파일 오류가 납니다.

**`CustomAuthenticationFilter.java`**: import

- 왜 빠졌나: 아래 "사용자 객체 만들기"에서 `new User(…)`가 `new SecurityUser(…)`로 바뀌면서, 필터 안에 `User`라는 이름을 쓰는 곳이 하나도 남지 않았습니다. 쓰지 않는 import는 지웁니다.

전 (002):

```java
15  import org.springframework.security.core.context.SecurityContextHolder;
16  import org.springframework.security.core.userdetails.User;
17  import org.springframework.security.core.userdetails.UserDetails;
```

후 (003):

```java
15  import org.springframework.security.core.context.SecurityContextHolder;
16  import org.springframework.security.core.userdetails.UserDetails;
```

- 전의 **[16]** `User` import를 지웠습니다. 필터가 더는 `User`를 직접 만들지 않기 때문입니다. `SecurityUser`는 필터와 같은 패키지라서 import가 필요 없습니다. 이 한 줄 때문에 아래 줄 번호가 1씩 당겨집니다.

**`CustomAuthenticationFilter.java`**: 사용자 객체 만들기

- 왜 바꿨나: 필터는 이 시점에 인증된 `member`의 `id`와 `name`을 이미 알고 있습니다. 그런데 전의 코드는 `username`만 넘겨서 나머지를 버리고 있었습니다. 알고 있는 값을 버리지 않고 `SecurityContext`까지 실어 보내려고 `SecurityUser`로 바꿉니다.

전 (002):

```java
121          UserDetails user = new User(
122                  member.getUsername(),
123                  "",
124                  List.of()
125          );
```

후 (003):

```java
120          UserDetails user = new SecurityUser(
121                  member.getId(),
122                  member.getUsername(),
123                  member.getName(),
124                  List.of()
125          );
```

- **[120]** 만드는 클래스가 `User`에서 `SecurityUser`로 바뀌었습니다. 변수 타입은 그대로 `UserDetails`입니다. 아래의 `user.getPassword()`, `user.getAuthorities()`가 `UserDetails`의 메서드라서 고칠 필요가 없습니다.
- **[121]** 추가된 줄입니다. 회원 번호를 넘깁니다. 토큰이 유효했으면 토큰의 `id`, 아니면 DB에서 찾은 회원의 `id`입니다. 글 작성자 지정, 본인 확인처럼 "누구인지"를 쓰는 코드가 실제로 필요로 하는 값이 `username`이 아니라 `id`이기 때문에 넣습니다.
- **[122]** 그대로입니다(`username`).
- **[123]** 바뀐 줄입니다. 전에는 이 자리가 비밀번호 `""`였습니다.
  - `""`가 빠진 이유: 비밀번호는 언제나 빈 문자열이라 부르는 쪽이 매번 적을 필요가 없습니다. 그래서 `SecurityUser` 생성자 안(`super(username, "", authorities)`)으로 옮겼습니다. 부르는 쪽에서 실수로 진짜 비밀번호를 넘길 여지도 없어집니다.
  - `member.getName()`이 들어온 이유: 응답이나 화면에 "누가"를 보여 줄 때 쓰는 값이 이름이기 때문입니다. 토큰에 `name`을 넣어 둔 것(practiceSecurity5 커밋 003)과 같은 이유입니다.
- **[124]** 그대로입니다. 권한은 아직 빈 목록이고 다음 커밋(118강)에서 채웁니다.
- **[125]** 그대로입니다. 전체 줄 수는 "import 1줄 삭제, 인자 1줄 추가"라서 140줄 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). `SecurityContext`에 담기는 객체의 종류만 바뀌었고 아직 아무도 꺼내 쓰지 않으므로 동작은 같습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![003 diff](docs/images/003-diff.png)

### 확인 질문과 답

- Q. `SecurityUser`가 `Member`를 필드로 통째로 갖고 있으면 더 편하지 않나요?
  - A. `Member`는 JPA 엔티티입니다. 토큰으로 인증한 경우의 `Member`는 `id`, `username`, `name`만 채운 "반쪽" 객체라서 통째로 들고 다니면 나머지 필드가 있는 것처럼 오해하기 쉽습니다. 필요한 값만 따로 담는 편이 분명합니다. 필요할 때 이 값들로 `Member`를 다시 만드는 것이 123강입니다.
- Q. 변수 타입을 `SecurityUser`가 아니라 `UserDetails`로 둔 이유는 무엇인가요?
  - A. 이 필터에서는 `getPassword()`, `getAuthorities()`만 쓰는데 둘 다 `UserDetails`에 있습니다. 필요한 만큼만 아는 타입으로 받은 것입니다. 나중에 `id`를 꺼낼 때는 `SecurityContext`에서 꺼낸 principal을 `SecurityUser`로 바꿔(캐스팅) 씁니다.
- Q. 로그인(`POST /api/v1/members/login`)은 인증인가요?
  - A. 시큐리티 용어로는 아닙니다. 로그인은 `username`·`password`를 주고 인증 정보(`apiKey`, `accessToken`)를 받는 일이고, 인증은 그 뒤 모든 요청에서 필터가 그 정보를 확인하는 일입니다.

## 커밋 004: 시큐리티가 인가할 수 있도록 요청자가 관리자인지 알려 준다 (118강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 관리자면 `ROLE_ADMIN` 권한 하나, 아니면 빈 권한 목록을 만들어 `SecurityUser`에 넘김. import 3줄 |

### 왜 바꾸나 (118강)

- 커밋 002~003에서 `SecurityContext`에 "누구인지"(`id`, `username`, `name`)는 넣었지만, 권한 목록은 늘 빈 목록(`List.of()`)이었습니다.
- 다음 커밋(119강)에서 "`/api/*/adm/**`는 관리자만"이라는 인가를 시큐리티에 맡깁니다. 시큐리티는 이 판단을 `Member.isAdmin()`이 아니라 **`SecurityContext`에 들어 있는 권한 목록**만 보고 합니다. 시큐리티는 `Member`를 모르기 때문입니다(114강).
- 그래서 우리가 아는 사실("이 회원은 관리자다")을 시큐리티가 아는 말(`ROLE_ADMIN` 권한)로 바꿔서 넣어 줍니다. 이 커밋이 없으면 119강에서 관리자도 관리자용 API에 들어가지 못합니다.
- 지금은 `SecurityConfig`가 모든 요청을 `permitAll()`하고 있어서 이 권한을 보는 곳이 아직 없습니다. 그래서 동작은 바뀌지 않습니다.

**권한과 역할(Role)**

- 시큐리티에서 권한은 문자열 하나입니다(`GrantedAuthority`). 그중 `ROLE_`로 시작하는 권한을 **역할**이라고 부릅니다.
- 119강에서 쓸 `hasRole("ADMIN")`은 앞에 `ROLE_`을 붙여 `ROLE_ADMIN` 권한이 있는지 봅니다. 그래서 여기서는 반드시 `ROLE_` 접두사를 붙여 넣어야 합니다. `"ADMIN"`만 넣으면 `hasRole("ADMIN")`이 일치하지 않습니다.

### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`**: import

- 왜 추가했나: 아래 [123~124]에서 권한 목록을 직접 만들면서 처음 쓰는 타입 세 개입니다.

전 (003):

```java
14  import org.springframework.security.core.Authentication;
15  import org.springframework.security.core.context.SecurityContextHolder;
...
20  import java.io.IOException;
21  import java.util.List;
```

후 (004):

```java
14  import org.springframework.security.core.Authentication;
15  import org.springframework.security.core.GrantedAuthority;
16  import org.springframework.security.core.authority.SimpleGrantedAuthority;
17  import org.springframework.security.core.context.SecurityContextHolder;
...
22  import java.io.IOException;
23  import java.util.Collection;
24  import java.util.List;
```

- **[15]** `GrantedAuthority`: "권한 하나"를 나타내는 인터페이스입니다. [123]에서 권한 목록 변수의 타입에 씁니다.
- **[16]** `SimpleGrantedAuthority`: `GrantedAuthority`의 가장 단순한 구현체로, 권한 이름 문자열 하나만 담습니다. [124]에서 `ROLE_ADMIN` 권한을 실제로 만들 때 씁니다. 인터페이스(`GrantedAuthority`)는 `new`로 만들 수 없어서 구현체가 따로 필요합니다.
- **[23]** `Collection`: [123] 변수의 타입입니다. `List`가 아닌 이유는 `SecurityUser` 생성자(커밋 003)와 부모 `User`가 받는 타입이 `Collection<? extends GrantedAuthority>`이기 때문에 그대로 맞춘 것입니다.
- import가 3줄 늘어서 아래 줄 번호가 3씩 밀립니다.

**`CustomAuthenticationFilter.java`**: 권한 목록 만들기

- 왜 바꿨나: 전에는 권한 자리에 빈 목록을 바로 넣었습니다. 이제 회원이 관리자인지에 따라 내용이 달라지므로, 먼저 변수로 계산한 뒤 넘깁니다.

전 (003):

```java
120          UserDetails user = new SecurityUser(
121                  member.getId(),
122                  member.getUsername(),
123                  member.getName(),
124                  List.of()
125          );
```

후 (004):

```java
123          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
124                  List.of(new SimpleGrantedAuthority("ROLE_ADMIN")) : List.of();
125
126          UserDetails user = new SecurityUser(
127                  member.getId(),
128                  member.getUsername(),
129                  member.getName(),
130                  authorities
131          );
```

- **[123]** 추가된 줄입니다. 권한 목록을 담을 변수를 만들고, `member.isAdmin()`으로 관리자인지 판단합니다.
  - `isAdmin()`은 기존 `Member`의 메서드입니다(`username`이 `system` 또는 `admin`이면 관리자, practiceSecurity5 커밋 008). 관리자 판단 기준을 필터에 다시 적지 않고 `Member`의 것을 그대로 써서, 기준이 바뀌어도 한 곳만 고치면 되게 합니다.
  - 토큰으로 인증한 경우 `member`는 `id`, `username`, `name`만 채운 객체인데, `isAdmin()`은 `username`만 보므로 DB 조회 없이도 정확히 판단됩니다.
- **[124]** 추가된 줄입니다. 관리자면 `ROLE_ADMIN` 권한 하나가 든 목록, 아니면 빈 목록입니다(`조건 ? 참일 때 : 거짓일 때`).
  - 관리자가 아닌 회원에게 `ROLE_USER` 같은 권한을 따로 주지 않은 이유: 지금 필요한 구분은 "관리자인가 아닌가" 하나뿐이고, "로그인했는가"는 권한이 아니라 `SecurityContext`에 인증 정보가 있는지로 시큐리티가 판단합니다(120강의 `authenticated()`).
- **[125]** 빈 줄입니다.
- **[126~129]** 그대로입니다(위치만 6줄 밀림).
- **[130]** 바뀐 줄입니다. 전의 `List.of()`(항상 빈 목록) 대신 [123]에서 계산한 `authorities`를 넘깁니다. 이 값이 `SecurityUser` → `user.getAuthorities()` → `Authentication`으로 이어져 `SecurityContext`까지 들어갑니다.
- **[131]** 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 권한을 보는 인가 규칙이 아직 없으므로 동작은 바뀌지 않습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![004 diff](docs/images/004-diff.png)

### 확인 질문과 답

- Q. `"ROLE_ADMIN"` 대신 `"ADMIN"`으로 넣으면 어떻게 되나요?
  - A. 119강의 `hasRole("ADMIN")`은 내부에서 `ROLE_`을 붙여 `ROLE_ADMIN`을 찾으므로 일치하지 않아, 관리자도 403을 받게 됩니다. `"ADMIN"`으로 넣고 싶다면 규칙 쪽을 `hasAuthority("ADMIN")`으로 써야 합니다.
- Q. 이 권한 목록은 어디에 저장되나요? 다음 요청에도 남나요?
  - A. 이번 요청의 `SecurityContext`에만 있고 요청이 끝나면 사라집니다. 다음 요청이 오면 필터가 다시 인증하고 `isAdmin()`으로 다시 계산합니다.
- Q. 관리자 판단이 `username`이 `admin`인지로 되어 있는데, 토큰을 조작해서 `username`을 `admin`으로 바꾸면 관리자가 되나요?
  - A. 안 됩니다. 토큰 내용을 바꾸면 서명이 맞지 않아 `payload()`가 `null`이 되고(practiceSecurity5 76강 메모), `apiKey`로 인증하게 됩니다. 그러면 `member`는 DB에서 찾은 진짜 회원입니다.

## 커밋 005: 관리자용 API의 인가를 시큐리티에 맡기고, 인증·인가 실패 응답을 우리 형식으로 맞춘다 (119강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `/api/*/adm/**`는 `ROLE_ADMIN`만 허용하는 규칙 1줄. 시큐리티가 인증·인가에 실패했을 때의 응답(401, 403)을 우리 JSON 형식으로 쓰는 `exceptionHandling` 33줄 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | `t3`, `t4`(권한 없음)에서 "컨트롤러가 처리했는지" 확인 2줄씩 제거 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1AdmPostControllerTest.java` | `t2`(권한 없음)에서 같은 확인 2줄 제거 |

- 119강은 참고 코드에서 커밋 네 개입니다. 앞의 세 개(규칙 추가 → 테스트 수정 → 실패 응답 형식 맞추기)는 따로 떼면 테스트가 깨진 상태가 되므로 이 커밋 하나로 합쳤습니다. 네 번째(컨트롤러의 수동 인가 코드 제거)는 다음 커밋 006입니다.
- 참고 코드와 다른 점: 참고 코드는 회원 테스트만 고쳤지만, 이 저장소에는 글 통계 API의 권한 테스트(`ApiV1AdmPostControllerTest.t2`)도 있어서 같이 고쳤습니다.

### 왜 바꾸나

- 지금까지 관리자용 API는 액션 메서드마다 같은 네 줄(`rq.getActor()` → `isAdmin()`이 아니면 `403-1` 예외)을 **손으로** 넣어 막았습니다(practiceSecurity5 커밋 008). 관리자용 API를 새로 만들 때 이 네 줄을 빠뜨리면 그 API는 누구나 쓸 수 있게 됩니다.
- 시큐리티에 "이 주소 모양은 관리자만"이라고 **한 줄로 선언**해 두면, 그 모양의 주소는 앞으로 만들 것까지 전부 자동으로 막힙니다. 이것이 선언적 인가입니다.
- 커밋 002~004가 이 한 줄을 위한 준비였습니다. 필터가 "누구인지"와 "관리자인지(`ROLE_ADMIN`)"를 `SecurityContext`에 넣어 두었기 때문에, 시큐리티가 이제 그것을 보고 판단할 수 있습니다.
- 그런데 시큐리티가 막을 때 내보내는 기본 응답은 **본문이 비어 있는** 403입니다. 우리 API는 실패해도 `resultCode`, `msg`가 있는 JSON을 주기로 했으므로, 시큐리티의 실패 응답도 같은 형식으로 바꿔 줍니다.

**`authorizeHttpRequests`는 위에서부터 처음 맞는 규칙 하나만 적용한다**

```java
.requestMatchers("/api/*/adm/**").hasRole("ADMIN") // 이 줄과 아래 줄의 순서가 바뀌면 이야기가 완전히 달라진다
.requestMatchers("/**").permitAll()
```

- 요청 주소를 위 규칙부터 차례로 대 보고, **처음 맞는 규칙**에서 판단을 끝냅니다. 아래 규칙은 보지 않습니다.
- `/**`는 모든 주소에 맞습니다. 그래서 `/**` 줄이 위에 있으면 관리자용 주소도 거기서 `permitAll()`로 끝나 버리고, 관리자 규칙은 한 번도 쓰이지 않습니다. 좁은 규칙을 위에, 넓은 규칙을 아래에 둡니다.

**`*`와 `**`**

| 기호 | 뜻 | `/api/*/adm/**`에서 |
|---|---|---|
| `*` | 한 칸만 아무거나 | `v1`, `v2`처럼 버전 자리 한 칸 |
| `**` | 여러 칸 아무거나(0칸 포함) | `/members`, `/members/1`, `/posts/count` 등 뒤쪽 전부 |

- 맞는 주소: `/api/v1/adm/members`, `/api/v2/adm/posts/1`
- 안 맞는 주소: `/api/adm/members`(가운데 한 칸이 없음), `/api/v1/posts`(`adm`이 없음)

**인증 실패(401)와 인가 실패(403)**

| 상황 | 시큐리티가 부르는 것 | 우리 응답 |
|---|---|---|
| 인증 정보 없이(익명으로) 권한이 필요한 주소 요청 | `authenticationEntryPoint` | 401, `401-1 로그인 후 이용해주세요.` |
| 인증은 됐는데 권한이 모자람 | `accessDeniedHandler` | 403, `403-1 권한이 없습니다.` |

- 401은 "누구인지 모르겠다", 403은 "누구인지는 알지만 안 된다"입니다. 익명 사용자는 로그인하면 될 수도 있으므로 403이 아니라 401을 줍니다.

### 규칙 한 줄만 넣었을 때: 테스트 3개 실패

```
ApiV1AdmMemberControllerTest > 다건조회, without permission FAILED
    java.lang.AssertionError: No handler
ApiV1AdmMemberControllerTest > 단건조회, without permission FAILED
    java.lang.AssertionError: No handler
ApiV1AdmPostControllerTest > count, without permission FAILED
    java.lang.AssertionError: No handler
39 tests completed, 3 failed
```

- 세 테스트 모두 `user1`(일반 회원)으로 관리자용 API를 부르고 403-1을 기대합니다.
- 실패 이유 1, `No handler`: 테스트는 "`ApiV1AdmMemberController.getItems`가 처리했다"를 확인하는데, 이제 시큐리티가 컨트롤러 **앞에서** 막으므로 처리한 컨트롤러가 없습니다. → 테스트에서 그 확인 2줄을 지웁니다.
- 실패 이유 2: 이때 응답은 상태 403, 오류 메시지 `Forbidden`, 본문은 비어 있었습니다. 확인 2줄을 지워도 다음 줄 `jsonPath("$.resultCode")`에서 실패합니다. → `exceptionHandling`으로 본문을 채웁니다.

### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 파일 기준입니다.

**`SecurityConfig.java`**: 관리자 규칙

- 왜 추가했나: 관리자용 주소 전체를 한 줄로 막기 위해서입니다. 이 줄이 없으면 관리자 인가는 계속 컨트롤러의 수동 코드에만 의존합니다.

전 (004):

```java
22                                  .requestMatchers("/favicon.ico").permitAll()
23                                  .requestMatchers("/h2-console/**").permitAll()
24                                  .requestMatchers("/**").permitAll()
25                                  .anyRequest().authenticated()
```

후 (005):

```java
22                                  .requestMatchers("/favicon.ico").permitAll()
23                                  .requestMatchers("/h2-console/**").permitAll()
24                                  .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
25                                  .requestMatchers("/**").permitAll()
26                                  .anyRequest().authenticated()
```

- **[24]** 추가된 줄입니다. `/api/(한 칸)/adm/(나머지 전부)` 모양의 주소는 `ROLE_ADMIN` 권한이 있어야 합니다.
  - `hasRole("ADMIN")`은 앞에 `ROLE_`을 붙여 `ROLE_ADMIN`을 찾습니다. 커밋 004에서 필터가 관리자에게 넣어 준 바로 그 권한입니다.
  - `v1` 자리를 `*`로 둔 이유: 나중에 `/api/v2/adm/…`이 생겨도 이 규칙이 그대로 막아 주게 하려는 것입니다.
  - 위치가 [25] `/**` **위**인 이유: 처음 맞는 규칙만 적용되기 때문입니다. 아래에 두면 `/**`의 `permitAll()`이 먼저 걸려 아무 효과가 없습니다.
- **[25~26]** 그대로입니다(1줄 밀림). 관리자용이 아닌 주소는 여전히 전부 허용입니다. 로그인 확인은 아직 컨트롤러의 `rq.getActor()`가 합니다(120강에서 시큐리티로 옮김).

**`SecurityConfig.java`**: 실패 응답 형식

- 왜 추가했나: 시큐리티의 기본 실패 응답은 본문이 없습니다. 클라이언트는 실패 이유를 `resultCode`, `msg`로 읽도록 만들어져 있으므로, 시큐리티가 막은 경우에도 같은 형식을 받아야 합니다.
- 왜 `GlobalExceptionHandler`에 넣지 않았나: 시큐리티의 인가는 필터 단계에서 일어나서 컨트롤러 예외를 처리하는 `@RestControllerAdvice`까지 오지 않습니다(practiceSecurity5 112강과 같은 이유). 시큐리티가 실패했을 때 부를 곳을 시큐리티 설정에 직접 등록해야 합니다.

전 (004):

```java
33                  .csrf(AbstractHttpConfigurer::disable)
34                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
35
36          return http.build();
```

후 (005):

```java
34                  .csrf(AbstractHttpConfigurer::disable)
35                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
36                  .exceptionHandling(
37                          exceptionHandling -> exceptionHandling
38                                  .authenticationEntryPoint(
39                                          (request, response, authException) -> {
40                                              response.setContentType("application/json;charset=UTF-8");
41
42                                              response.setStatus(401);
43                                              response.getWriter().write(
44                                                      """
45                                                              {
46                                                                   "resultCode": "401-1",
47                                                                   "msg": "로그인 후 이용해주세요."
48                                                              }
49                                                              """
50                                              );
51                                          }
52                                  )
53                                  .accessDeniedHandler(
54                                          (request, response, accessDeniedException) -> {
55                                              response.setContentType("application/json;charset=UTF-8");
56
57                                              response.setStatus(403);
58                                              response.getWriter().write(
59                                                      """
60                                                              {
61                                                                   "resultCode": "403-1",
62                                                                   "msg": "권한이 없습니다."
63                                                              }
64                                                              """
65                                              );
66                                          }
67                                  )
68                  );
69
70          return http.build();
```

- **[35]** 바뀐 줄입니다. 끝의 `;`가 빠졌습니다. 설정이 여기서 끝나지 않고 [36]의 `.exceptionHandling(…)`으로 이어지기 때문입니다. `;`는 [68]로 옮겨 갔습니다.
- **[36~37]** 시큐리티가 인증·인가에 실패했을 때 어떻게 할지 정하는 설정을 엽니다.
- **[38]** `authenticationEntryPoint`: **인증 정보가 없는(익명) 요청**이 권한이 필요한 주소에 왔을 때 부를 코드를 등록합니다. 등록하지 않으면 시큐리티가 기본 동작(본문 없는 403)을 합니다.
- **[39]** 람다입니다. 요청, 응답, 그리고 왜 실패했는지를 담은 예외를 받습니다. 예외는 쓰지 않습니다. 메시지를 우리 말로 고정하기 때문입니다.
- **[40]** 응답이 JSON이고 UTF-8임을 알립니다. `charset=UTF-8`을 붙인 이유는 practiceSecurity5 커밋 015에서 확인한 것과 같습니다. 붙이지 않으면 실제 서버에서 한글이 `?`로 깨집니다. `getWriter()`보다 **먼저** 불러야 적용됩니다.
- **[41]** 빈 줄입니다.
- **[42]** 상태 코드 401입니다. "누구인지 모르겠다"는 뜻입니다.
- **[43~50]** 본문을 직접 씁니다. 컨트롤러 밖이라 객체를 JSON으로 바꿔 주는 스프링 MVC의 도움이 없어서 문자열(텍스트 블록 `"""`)로 씁니다.
  - 코드와 메시지를 `401-1 로그인 후 이용해주세요.`로 한 이유: 컨트롤러의 `rq.getActor()`가 로그인 안 한 요청에 주던 것과 **똑같이** 맞춘 것입니다. 누가 막았든 클라이언트가 받는 응답이 같아야 합니다.
- **[51~52]** 람다와 `authenticationEntryPoint`를 닫습니다.
- **[53]** `accessDeniedHandler`: **인증은 됐는데 권한이 모자란 요청**일 때 부를 코드를 등록합니다. `user1`이 관리자용 API를 부르는 경우가 여기입니다.
- **[54]** 람다입니다. 세 번째 인자가 `AccessDeniedException`(접근 거부)인 점만 다릅니다.
- **[55]** [40]과 같은 이유입니다.
- **[56]** 빈 줄입니다.
- **[57]** 상태 코드 403입니다. "누구인지는 알지만 안 된다"는 뜻입니다.
- **[58~65]** 본문입니다. `403-1 권한이 없습니다.`는 컨트롤러의 수동 인가 코드가 던지던 것과 같은 코드·메시지입니다. 그래서 테스트의 `jsonPath` 기대값을 고칠 필요가 없습니다.
- **[66~67]** 람다와 `accessDeniedHandler`를 닫습니다.
- **[68]** `exceptionHandling`을 닫고 `http` 설정 문장을 끝냅니다(`;`).
- **[69~70]** 그대로입니다(34줄 밀림).

**`ApiV1AdmMemberControllerTest.java`**: `t3`(다건조회, 권한 없음), `t4`(단건조회, 권한 없음)

- 왜 뺐나: 이 두 줄은 "요청이 컨트롤러의 그 메서드까지 갔다"를 확인합니다. 이제 권한 없는 요청은 시큐리티에서 끝나 컨트롤러에 가지 않으므로, 남겨 두면 `No handler`로 실패합니다. 컨트롤러에 가지 않는 것이 이번 커밋이 의도한 동작입니다.

전 (004), `t3`:

```java
77          resultActions
78                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
79                  .andExpect(handler().methodName("getItems"))
80                  .andExpect(status().isForbidden())
81                  .andExpect(jsonPath("$.resultCode").value("403-1"))
82                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

후 (005), `t3`:

```java
77          resultActions
78                  .andExpect(status().isForbidden())
79                  .andExpect(jsonPath("$.resultCode").value("403-1"))
80                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

전 (004), `t4`:

```java
128          resultActions
129                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
130                  .andExpect(handler().methodName("getItem"))
131                  .andExpect(status().isForbidden())
132                  .andExpect(jsonPath("$.resultCode").value("403-1"))
133                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

후 (005), `t4`:

```java
126          resultActions
127                  .andExpect(status().isForbidden())
128                  .andExpect(jsonPath("$.resultCode").value("403-1"))
129                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

- 전의 **[78~79]**, **[129~130]**을 지웠습니다. `t4`는 위에서 2줄이 먼저 빠져서 시작 줄이 128 → 126으로 당겨졌습니다.
- 남은 세 줄(상태 403, `resultCode`, `msg`)은 그대로입니다. 클라이언트가 받는 응답은 달라지면 안 되기 때문에 이 확인은 남깁니다. 이 세 줄이 통과하는 것이 [53~67]을 추가한 효과입니다.
- 관리자로 부르는 `t1`, `t2`의 `handler()` 확인은 그대로 둡니다. 관리자 요청은 시큐리티를 통과해 컨트롤러까지 가기 때문입니다. 그래서 `ApiV1AdmMemberController` import도 계속 쓰입니다.

**`ApiV1AdmPostControllerTest.java`**: `t2`(count, 권한 없음)

- 왜 뺐나: 위와 같은 이유입니다. `/api/v1/adm/posts/count`도 `/api/*/adm/**`에 맞으므로 시큐리티가 먼저 막습니다.

전 (004):

```java
67          resultActions
68                  .andExpect(handler().handlerType(ApiV1AdmPostController.class))
69                  .andExpect(handler().methodName("count"))
70                  .andExpect(status().isForbidden())
71                  .andExpect(jsonPath("$.resultCode").value("403-1"))
72                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

후 (005):

```java
67          resultActions
68                  .andExpect(status().isForbidden())
69                  .andExpect(jsonPath("$.resultCode").value("403-1"))
70                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

- 전의 **[68~69]**를 지웠습니다. 남은 세 줄은 그대로입니다.

**테스트 결과**

- 규칙 한 줄만 적용: 39개 중 3개 실패(위 참고).
- 전부 적용: `./gradlew test` 전체 통과 (39개).

**실제 서버에서 확인한 것**

| 요청 | 결과 |
|---|---|
| `GET /api/v1/adm/members` (인증 정보 없음) | 401, `401-1 로그인 후 이용해주세요.` (`authenticationEntryPoint`) |
| `GET /api/v1/adm/members` + `Bearer user1` | 403, `403-1 권한이 없습니다.` (`accessDeniedHandler`) |
| `GET /api/v1/adm/members` + `Bearer admin` | 200, 회원 목록 |
| `GET /api/v1/adm/members` + `Bearer wrong-api-key` | 401, `401-3 API 키가 유효하지 않습니다.` (시큐리티 인가보다 앞의 우리 필터가 막음) |
| `GET /api/v1/adm/posts/count`, `GET /api/v1/adm/members/1` + `Bearer user1` | 403, `403-1` |
| `GET /api/v1/posts` (인증 정보 없음) | 200. 관리자용 주소가 아니므로 `/**` 규칙으로 허용 |
| `GET /api/v2/adm/nothing` + `Bearer user1` | **403**. 컨트롤러가 없는 주소인데도 주소 모양만으로 막힘 |
| `GET /api/v2/adm/nothing` + `Bearer admin` | 404. 인가는 통과했고 실제로 없는 주소라서 |

- 아래 두 줄이 선언적 인가의 효과입니다. 아직 만들지 않은 관리자용 주소도 이미 보호되고 있습니다.

**결과 화면**: Swagger에서 `GET /api/v1/adm/members` 실행

`user1`로 Authorize, 전 (004): 컨트롤러의 수동 코드가 막고 `GlobalExceptionHandler`가 응답. `"data": null`이 있음

![005 user1 전](docs/images/005-adm-user1-before.png)

`user1`로 Authorize, 후 (005): 시큐리티가 막고 `accessDeniedHandler`가 응답. `resultCode`, `msg`만 있음

![005 user1 후](docs/images/005-adm-user1.png)

Authorize 없이, 전 (004): 컨트롤러의 `rq.getActor()`가 막음

![005 익명 전](docs/images/005-adm-anon-before.png)

Authorize 없이, 후 (005): 시큐리티가 막고 `authenticationEntryPoint`가 응답

![005 익명 후](docs/images/005-adm-anon.png)

`admin`으로 Authorize, 후 (005): 시큐리티를 통과해 컨트롤러가 응답

![005 admin](docs/images/005-adm-admin.png)

### 확인 질문과 답

- Q. [24]와 [25]의 순서를 바꾸면 어떻게 되나요?
  - A. 모든 주소가 먼저 `/**`의 `permitAll()`에 걸려서 관리자 규칙이 쓰이지 않습니다. 시큐리티는 누구든 통과시키고, 다시 컨트롤러의 수동 코드만이 막게 됩니다(다음 커밋에서 그 코드를 지우면 완전히 뚫립니다).
- Q. 컨트롤러에는 아직 `if (!actor.isAdmin()) throw …`가 남아 있는데, 지금은 누가 막고 있나요?
  - A. 시큐리티입니다. 관리자가 아닌 요청은 컨트롤러에 도착하기 전에 끝나므로, 컨트롤러의 그 코드는 관리자만 지나가며 항상 통과합니다. 쓸모가 없어졌으므로 다음 커밋에서 지웁니다.
- Q. 전과 후의 응답 본문이 조금 다른데(`"data": null` 유무) 괜찮나요?
  - A. `resultCode`와 `msg`가 같아서 테스트와 일반적인 클라이언트 처리에는 문제가 없습니다. practiceSecurity5 커밋 015의 필터 응답과 같은 경우입니다.
- Q. 틀린 `apiKey`로 관리자용 API를 부르면 왜 `401-1`이 아니라 `401-3`인가요?
  - A. 우리 필터(`CustomAuthenticationFilter`)가 시큐리티의 인가보다 앞에 있기 때문입니다. 필터가 `apiKey`를 확인하다 `401-3`으로 요청을 끝내므로 인가 단계까지 가지 않습니다.

## 커밋 006: 관리자용 컨트롤러에서 손으로 하던 인가 코드를 지운다 (119강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `getItems`, `getItem`의 관리자 확인 4줄씩 삭제. 더는 쓰지 않는 `Rq` 필드와 import 2줄 삭제 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | `count`의 관리자 확인 4줄 삭제. `Rq` 필드와 import 3줄 삭제 |

- 참고 코드의 119강 네 번째 커밋(119-4)입니다. 참고 코드와 같습니다.

### 왜 바꾸나

- 커밋 005부터 `/api/*/adm/**`는 시큐리티가 `ROLE_ADMIN`이 아니면 컨트롤러에 들어오기 **전에** 막습니다.
- 그래서 관리자용 액션 메서드 안에 들어온 요청은 **항상 관리자**입니다. 메서드 첫머리의 `if (!actor.isAdmin()) throw …`는 이제 한 번도 참이 될 수 없는 검사입니다.
- 쓸모없는 검사를 남겨 두면 두 가지가 나쁩니다.
  - 읽는 사람이 "인가는 여기서 하는구나"라고 오해합니다. 실제로 막는 곳은 `SecurityConfig`입니다.
  - 요청마다 `rq.getActor()`가 실행됩니다. 토큰이 무효인 경우 등에는 필터가 이미 한 인증을 한 번 더 하고, DB 조회나 토큰 재발급까지 다시 할 수 있습니다(practiceSecurity5 커밋 015에서 본 쿠키 2번 문제).
- 이 정리로 액션 메서드에는 **그 기능이 하는 일**만 남습니다. 관리자인지 확인하는 일은 `SecurityConfig` 한 줄이 전부 맡습니다.

### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 파일 기준입니다.

**`ApiV1AdmMemberController.java`**: import

- 왜 빠졌나: 아래에서 관리자 확인 코드를 지우면 `ServiceException`(예외 던지기)과 `Rq`(현재 사용자 꺼내기)를 쓰는 곳이 하나도 남지 않습니다. 쓰지 않는 import는 지웁니다.

전 (005):

```java
 3  import com.back.domain.member.member.dto.MemberWithUsernameDto;
 4  import com.back.domain.member.member.entity.Member;
 5  import com.back.domain.member.member.service.MemberService;
 6  import com.back.global.exception.ServiceException;
 7  import com.back.global.rq.Rq;
 8  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
```

후 (006):

```java
 3  import com.back.domain.member.member.dto.MemberWithUsernameDto;
 4  import com.back.domain.member.member.entity.Member;
 5  import com.back.domain.member.member.service.MemberService;
 6  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
```

- 전의 **[6]** `ServiceException`, **[7]** `Rq`를 지웠습니다.
- **[4]** `Member` import는 남깁니다. 관리자 확인에서 `Member actor`로 쓰던 것과 별개로, `getItems`의 `List<Member> members`, `getItem`의 `Member member`가 여전히 쓰기 때문입니다.

**`ApiV1AdmMemberController.java`**: 필드

- 왜 빠졌나: `rq`는 `rq.getActor()` 한 가지 용도로만 주입받았습니다. 그 호출이 모두 사라지므로 필드도 필요 없습니다. 남겨 두면 쓰지 않는 의존성을 스프링이 계속 주입합니다.

전 (005):

```java
24  public class ApiV1AdmMemberController {
25      private final MemberService memberService;
26      private final Rq rq;
```

후 (006):

```java
22  public class ApiV1AdmMemberController {
23      private final MemberService memberService;
```

- 전의 **[26]**을 지웠습니다. `@RequiredArgsConstructor`가 `final` 필드로 생성자를 만들기 때문에, 필드를 지우면 생성자 인자도 자동으로 하나 줄어듭니다. 따로 고칠 코드는 없습니다.

**`ApiV1AdmMemberController.java`**: `getItems`, `getItem`

- 왜 빠졌나: 위 "왜 바꾸나" 그대로입니다. 이 자리까지 온 요청은 이미 시큐리티가 관리자임을 확인했습니다.

전 (005):

```java
28      @GetMapping
29      @Transactional(readOnly = true)
30      public List<MemberWithUsernameDto> getItems() {
31          Member actor = rq.getActor();
32
33          if (!actor.isAdmin())
34              throw new ServiceException("403-1", "권한이 없습니다.");
35
36          List<Member> members = memberService.findAll();
...
43      @GetMapping("/{id}")
44      @Transactional(readOnly = true)
45      public MemberWithUsernameDto getItem(@PathVariable int id) {
46          Member actor = rq.getActor();
47
48          if (!actor.isAdmin())
49              throw new ServiceException("403-1", "권한이 없습니다.");
50
51          Member member = memberService.findById(id).get();
```

후 (006):

```java
25      @GetMapping
26      @Transactional(readOnly = true)
27      public List<MemberWithUsernameDto> getItems() {
28          List<Member> members = memberService.findAll();
...
35      @GetMapping("/{id}")
36      @Transactional(readOnly = true)
37      public MemberWithUsernameDto getItem(@PathVariable int id) {
38          Member member = memberService.findById(id).get();
```

- 전의 **[31~35]**, **[46~50]**을 지웠습니다. 각각 "현재 사용자 꺼내기 → 관리자가 아니면 403-1 → 빈 줄"입니다.
  - 그 역할은 이제 `SecurityConfig`의 `.requestMatchers("/api/*/adm/**").hasRole("ADMIN")`(커밋 005)이 하고, 403-1 응답은 `accessDeniedHandler`가 씁니다.
  - 응답 코드·메시지가 같게 맞춰져 있어서(`403-1 권한이 없습니다.`) 클라이언트가 받는 응답은 달라지지 않습니다.
- **[28]**, **[38]** 그대로입니다. 메서드 첫 줄이 바로 그 기능의 본래 일(회원 목록 조회, 회원 하나 조회)이 됩니다.

**`ApiV1AdmPostController.java`**: import

- 왜 빠졌나: `Member`는 관리자 확인의 `Member actor`에서만 썼고, `ServiceException`과 `Rq`도 그 코드에서만 썼습니다. 회원 컨트롤러와 달리 이 컨트롤러는 다른 곳에서 `Member`를 쓰지 않으므로 세 개 모두 지웁니다.

전 (005):

```java
 1  package com.back.domain.post.post.controller;
 2
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.domain.post.post.service.PostService;
 5  import com.back.global.exception.ServiceException;
 6  import com.back.global.rq.Rq;
 7  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
```

후 (006):

```java
 1  package com.back.domain.post.post.controller;
 2
 3  import com.back.domain.post.post.service.PostService;
 4  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
```

- 전의 **[3]** `Member`, **[5]** `ServiceException`, **[6]** `Rq`를 지웠습니다.

**`ApiV1AdmPostController.java`**: 필드와 `count`

- 왜 빠졌나: 회원 컨트롤러와 같은 이유입니다.

전 (005):

```java
20  public class ApiV1AdmPostController {
21      private final PostService postService;
22      private final Rq rq;
...
29      @GetMapping("/count")
30      @Transactional(readOnly = true)
31      public AdmPostCountResBody count() {
32          Member actor = rq.getActor();
33
34          if (!actor.isAdmin())
35              throw new ServiceException("403-1", "권한이 없습니다.");
36
37          return new AdmPostCountResBody(
```

후 (006):

```java
17  public class ApiV1AdmPostController {
18      private final PostService postService;
...
25      @GetMapping("/count")
26      @Transactional(readOnly = true)
27      public AdmPostCountResBody count() {
28          return new AdmPostCountResBody(
```

- 전의 **[22]** `Rq` 필드를 지웠습니다.
- 전의 **[32~36]** 관리자 확인과 빈 줄을 지웠습니다. `count()`는 이제 글 수를 세어 돌려주는 한 문장만 남습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 권한 없는 요청은 커밋 005부터 시큐리티가 막고 있었으므로, 지운 코드는 테스트에서도 이미 실행되지 않던 코드입니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![006 diff](docs/images/006-diff.png)

### 확인 질문과 답

- Q. 커밋 005 없이 이 커밋만 적용하면 어떻게 되나요?
  - A. 관리자용 API가 누구에게나 열립니다. `SecurityConfig`가 `/**`를 `permitAll()`하고 있으니 `user1`도 회원 목록을 받게 됩니다. 그래서 반드시 "시큐리티에서 막기"(005)가 먼저, "컨트롤러에서 지우기"(006)가 나중입니다.
- Q. 그럼 일반 API의 `rq.getActor()`(글쓰기 등)도 지워도 되나요?
  - A. 아직 안 됩니다. 일반 API는 `SecurityConfig`에서 `permitAll()`이라 로그인 안 한 요청도 컨트롤러까지 옵니다. 그 요청을 `401-1`로 막는 것이 지금은 `rq.getActor()`입니다. 이것을 시큐리티로 옮기는 것이 다음 120강입니다.
- Q. 관리자 판단 기준(`isAdmin()`)은 이제 어디에 남아 있나요?
  - A. `CustomAuthenticationFilter`가 권한을 만들 때(커밋 004) 한 번 씁니다. 컨트롤러는 더 이상 관리자 판단을 직접 하지 않습니다.

## 커밋 007: 로그인이 필요한 API는 시큐리티가 입구에서 막는다 (120강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | 로그인 없이 쓸 수 있는 API(글·댓글 조회, 로그인, 로그아웃, 회원가입)만 골라 `permitAll()`. 나머지 `/api/*/**`는 `authenticated()`. 그 밖의 주소는 `permitAll()`. `HttpMethod` import 1줄 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t10`(인증 정보 없이 글 작성)에서 "컨트롤러가 처리했는지" 확인 2줄 제거 |

- 120강은 참고 코드에서 커밋 두 개(규칙 변경 → 테스트 수정)입니다. 규칙만 바꾸면 테스트 1개가 깨지므로 하나로 합쳤습니다.
- 참고 코드에서 빠진 `"/favicon.ico"`, `"/h2-console/**"` 규칙은 이 커밋에서도 지웠습니다. 마지막 줄 `anyRequest().permitAll()`이 그 주소들도 허용하기 때문입니다(아래 설명).

### 왜 바꾸나

- 커밋 006까지 관리자용이 아닌 API는 시큐리티가 `/**` 규칙으로 **전부 통과**시켰습니다. 로그인 안 한 사람이 글쓰기를 부르면, 요청이 컨트롤러까지 들어간 뒤에야 `rq.getActor()`가 `401-1`을 던져 막았습니다.
- 이 방식은 커밋 005의 관리자 확인과 같은 문제를 가집니다. 로그인이 필요한 액션 메서드마다 `rq.getActor()`를 불러야 막히고, 새 API에서 빠뜨리면 그대로 열립니다.
- 그래서 방향을 뒤집습니다.
  - 전: 기본은 **허용**, 막을 곳은 컨트롤러가 각자 막음
  - 후: `/api/` 아래는 기본이 **로그인 필요**, 로그인 없이 써도 되는 곳만 **골라서 허용**
- 기본을 "막기"로 두면, 허용 목록을 빠뜨렸을 때 생기는 일은 "로그인해야 쓸 수 있다"(불편)이지 "아무나 쓸 수 있다"(보안 사고)가 아닙니다. 실수의 방향이 안전한 쪽이 됩니다.

**로그인 없이 쓸 수 있는 API**

| API | 왜 허용하나 |
|---|---|
| `GET /api/v1/posts`, `GET /api/v1/posts/{id}` | 글 목록·상세는 누구나 읽을 수 있어야 함 |
| `GET /api/v1/posts/{postId}/comments`, `GET …/comments/{id}` | 댓글 목록·상세도 마찬가지 |
| `/api/v1/members/login` | 로그인하려는 사람은 아직 로그인 전이므로 |
| `/api/v1/members/logout` | 토큰이 만료돼 인증이 안 되는 사람도 쿠키를 지울 수 있어야 하므로 |
| `POST /api/v1/members` | 회원가입은 당연히 로그인 전에 하므로 |

### 규칙만 바꿨을 때: 테스트 1개 실패

```
ApiV1PostControllerTest > 글 작성, without authorization header FAILED
    java.lang.AssertionError: No handler
39 tests completed, 1 failed
```

- `t10`은 인증 정보 없이 `POST /api/v1/posts`를 부르고 `401-1`을 기대합니다.
- 이제 시큐리티가 컨트롤러 **앞에서** 막으므로 "`ApiV1PostController.write`가 처리했다"는 확인이 `No handler`로 실패합니다. 상태 코드·`resultCode`·`msg`는 커밋 005의 `authenticationEntryPoint`가 같은 값(`401-1 로그인 후 이용해주세요.`)으로 써 주므로 그대로 통과합니다.

### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 파일 기준입니다.

**`SecurityConfig.java`**: import

- 왜 추가했나: 아래 [24], [35]에서 "GET 요청일 때만", "POST 요청일 때만"처럼 HTTP 메서드로 규칙을 나누는 데 쓰는 `HttpMethod`입니다. 같은 주소 `/api/v1/posts`라도 읽기(GET)는 허용하고 쓰기(POST)는 로그인을 요구해야 하기 때문입니다.

전 (006):

```java
 5  import org.springframework.context.annotation.Configuration;
 6  import org.springframework.security.config.annotation.web.builders.HttpSecurity;
```

후 (007):

```java
 5  import org.springframework.context.annotation.Configuration;
 6  import org.springframework.http.HttpMethod;
 7  import org.springframework.security.config.annotation.web.builders.HttpSecurity;
```

- **[6]** 추가된 import입니다. 아래 줄 번호가 1씩 밀립니다.

**`SecurityConfig.java`**: 인가 규칙

- 왜 바꿨나: 위 "왜 바꾸나"의 방향 전환(기본 허용 → `/api/` 아래 기본 로그인 필요)을 규칙으로 옮긴 것입니다.

전 (006):

```java
21                  .authorizeHttpRequests(
22                          auth -> auth
23                                  .requestMatchers("/favicon.ico").permitAll()
24                                  .requestMatchers("/h2-console/**").permitAll()
25                                  .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
26                                  .requestMatchers("/**").permitAll()
27                                  .anyRequest().authenticated()
28                  )
```

후 (007):

```java
21                  .authorizeHttpRequests(
22                          auth -> auth
23                                  .requestMatchers(
24                                          HttpMethod.GET,
25                                          "/api/*/posts",
26                                          "/api/*/posts/{id:\\d+}",
27                                          "/api/*/posts/{postId:\\d+}/comments",
28                                          "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
29                                  ).permitAll()
30                                  .requestMatchers(
31                                          "/api/*/members/login",
32                                          "/api/*/members/logout"
33                                  ).permitAll()
34                                  .requestMatchers(
35                                          HttpMethod.POST,
36                                          "/api/*/members"
37                                  ).permitAll()
38                                  .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
39                                  .requestMatchers("/api/*/**").authenticated()
40                                  .anyRequest().permitAll()
41                  )
```

- 전의 **[23~24]** `favicon.ico`, `h2-console/**` 허용이 빠졌습니다. 새 [40] `anyRequest().permitAll()`이 `/api/`가 아닌 주소를 모두 허용하므로 따로 적을 필요가 없어졌습니다.
- **[23~29]** 추가된 규칙입니다. **GET 요청이고** 주소가 네 모양 중 하나면 허용합니다. 글·댓글을 읽는 API입니다.
  - **[24]** `HttpMethod.GET`: 이 규칙을 GET에만 적용합니다. 그래서 같은 주소에 오는 POST(글쓰기), PUT(수정), DELETE(삭제)는 이 규칙에 맞지 않고 아래 [39]로 내려가 로그인을 요구받습니다.
  - **[26]** `{id:\\d+}`: 경로 변수 `id`가 **숫자(`\d+`)일 때만** 맞습니다. 자바 문자열 안이라 역슬래시를 두 번 씁니다. 숫자로 제한한 이유는 `/api/v1/posts/abc` 같은 엉뚱한 주소까지 허용 목록에 넣지 않기 위해서입니다. 이런 주소는 [39]로 가서 401이 됩니다.
  - **[27~28]** 댓글 목록·상세입니다. `postId`, `id` 모두 숫자만 맞습니다.
- **[30~33]** 추가된 규칙입니다. 로그인·로그아웃은 **메서드에 상관없이** 허용합니다. 로그인은 로그인 전에 부르는 API이고, 로그아웃은 토큰이 만료돼도 쿠키를 지울 수 있어야 하기 때문입니다. HTTP 메서드를 지정하지 않으면 모든 메서드에 맞습니다.
- **[34~37]** 추가된 규칙입니다. `POST /api/*/members`(회원가입)만 허용합니다. 같은 주소에 다른 메서드가 생기면(예: 회원 목록 GET) 그것은 로그인이 필요해야 하므로 POST로 한정합니다.
- **[38]** 그대로입니다(커밋 005). 위치가 [39] **위**여야 합니다. [39]가 먼저 오면 관리자용 주소도 "로그인만 하면 통과"가 되어 `user1`도 관리자 API를 쓰게 됩니다.
- **[39]** 바뀐 줄입니다(전의 [26] `/**` `permitAll()` 자리). 위에서 허용하지 않은 **`/api/` 아래 모든 주소는 로그인이 필요**합니다.
  - `authenticated()`는 `SecurityContext`에 인증 정보가 있는지만 봅니다. 커밋 002에서 필터가 넣어 준 바로 그 정보입니다. 권한(`ROLE_ADMIN`)은 보지 않습니다.
  - 인증 정보 없는 요청이 여기 걸리면 시큐리티가 `authenticationEntryPoint`(커밋 005)를 불러 `401-1`을 응답합니다. 컨트롤러는 실행되지 않습니다.
- **[40]** 바뀐 줄입니다(전의 [27] `anyRequest().authenticated()` 자리). 위 어느 규칙에도 맞지 않는 주소, 즉 `/api/`가 아닌 주소(홈 `/`, Swagger UI, h2-console, favicon 등)는 허용합니다.
  - 전에는 `anyRequest().authenticated()`였지만 바로 위가 `/**`라서 실제로는 한 번도 쓰이지 않던 줄이었습니다. 이제 `/api/` 아래는 [39]가 다 맡으므로 마지막 줄은 "나머지는 허용"으로 바꿉니다.
  - 여기서 `authenticated()`로 두면 Swagger UI나 h2-console도 로그인해야 열리게 됩니다.

**`ApiV1PostControllerTest.java`**: `t10`(인증 정보 없이 글 작성)

- 왜 뺐나: 커밋 005의 관리자 테스트와 같은 이유입니다. 인증 정보 없는 글쓰기 요청이 이제 시큐리티에서 끝나 컨트롤러에 가지 않으므로, "컨트롤러가 처리했다"는 확인은 `No handler`로 실패합니다.

전 (006):

```java
239          resultActions
240                  .andExpect(handler().handlerType(ApiV1PostController.class))
241                  .andExpect(handler().methodName("write"))
242                  .andExpect(status().isUnauthorized())
243                  .andExpect(jsonPath("$.resultCode").value("401-1"))
244                  .andExpect(jsonPath("$.msg").value("로그인 후 이용해주세요."));
```

후 (007):

```java
239          resultActions
240                  .andExpect(status().isUnauthorized())
241                  .andExpect(jsonPath("$.resultCode").value("401-1"))
242                  .andExpect(jsonPath("$.msg").value("로그인 후 이용해주세요."));
```

- 전의 **[240~241]**을 지웠습니다. 남은 세 줄은 그대로입니다. 클라이언트가 받는 응답(401, `401-1`, 메시지)은 바뀌지 않아야 하기 때문입니다.

**테스트 결과**

- 규칙만 변경: 39개 중 1개 실패(`t10`, 위 참고).
- 테스트 수정까지: `./gradlew test` 전체 통과 (39개).

**실제 서버에서 확인한 것** (모두 인증 정보 없이, 마지막 두 줄만 `Bearer user1`)

| 요청 | 결과 | 걸린 규칙 |
|---|---|---|
| `GET /api/v1/posts`, `GET /api/v1/posts/1` | 200 | [23~29] |
| `GET /api/v1/posts/1/comments`, `GET …/comments/1` | 200 | [23~29] |
| `POST /api/v1/posts` | **401-1** | [39] |
| `PUT /api/v1/posts/1`, `DELETE /api/v1/posts/1` | **401-1** | [39] (GET이 아니라서 [23~29]에 안 맞음) |
| `POST /api/v1/posts/1/comments` | **401-1** | [39] |
| `GET /api/v1/members/me` | **401-1** | [39] |
| `POST /api/v1/members/login` | 200 | [30~33] |
| `DELETE /api/v1/members/logout` | 200 | [30~33] |
| `POST /api/v1/members` (입력값을 일부러 틀리게) | 400-1 (입력값 검증 오류) | [34~37]. 컨트롤러까지 갔다는 뜻 |
| `GET /api/v1/members` | **401-1** | [39] (POST만 허용했으므로) |
| `GET /api/v1/posts/abc` | **401-1** | [39] (`{id:\d+}`에 안 맞음) |
| `GET /`, `GET /swagger-ui/index.html` | 200 | [40] |
| `GET /api/v1/members/me` + `Bearer user1` | 200 | [39] 인증 통과 |
| `POST /api/v1/posts` + `Bearer user1` | 201 | [39] 인증 통과 |

**결과 화면**: Swagger에서 Authorize 없이 `POST /api/v1/posts` 실행

전 (006): 컨트롤러까지 들어간 뒤 `rq.getActor()`가 막고 `GlobalExceptionHandler`가 응답. `"data": null`이 있음

![007 전](docs/images/007-write-anon-before.png)

후 (007): 시큐리티가 컨트롤러 앞에서 막고 `authenticationEntryPoint`가 응답

![007 후](docs/images/007-write-anon.png)

### 확인 질문과 답

- Q. 새 API `GET /api/v1/posts/popular`(인기 글)를 만들면 로그인 없이 쓸 수 있나요?
  - A. 아닙니다. `popular`는 숫자가 아니라서 [26] `{id:\d+}`에 맞지 않고 [39]로 가서 로그인이 필요합니다. 공개하려면 허용 목록에 직접 추가해야 합니다. 빠뜨려도 "열리는" 사고가 아니라 "닫히는" 쪽이라 안전합니다.
- Q. 컨트롤러의 `rq.getActor()`는 이제 필요 없나요?
  - A. "로그인했는가"를 막는 역할은 시큐리티로 옮겨 왔습니다. 하지만 글 작성자를 정하거나 본인 확인을 할 때 "누구인지"를 알려면 여전히 `rq.getActor()`가 필요합니다. 그 안에서 인증을 또 하는 부분을 걷어 내는 것이 122강입니다.
- Q. [38]과 [39]의 순서를 바꾸면 어떻게 되나요?
  - A. `/api/v1/adm/members`가 먼저 `/api/*/**`의 `authenticated()`에 걸려 "로그인만 했으면 통과"가 됩니다. `user1`도 관리자 API를 쓰게 됩니다. 좁은 규칙이 넓은 규칙보다 위에 있어야 합니다.
- Q. 로그아웃을 왜 로그인 없이 허용하나요?
  - A. 로그아웃은 쿠키(`apiKey`, `accessToken`)를 지우는 API입니다. `apiKey`가 바뀌었거나 잘못된 쿠키를 가진 사람도 쿠키를 지워야 다시 로그인할 수 있습니다. 로그인을 요구하면 그런 사람은 영원히 로그아웃하지 못합니다.

## 커밋 008: 인증은 필터에서 한 번만 하고, `Rq`는 그 결과를 들고만 있는다 (121~122강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor()` 안의 인증 로직 55줄 삭제. 대신 필터가 넣어 주는 `actor` 필드와 getter·setter. `@RequestScope` 추가. `MemberService` 의존성과 import 정리 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 인증한 회원을 `rq.setActor(member)`로 `Rq`에 넣는 1줄 |

121강은 규칙을 한 줄 지웠다가 다시 넣는 강의라 최종 코드가 바뀌지 않습니다. 그래서 커밋하지 않고 아래에 실험 결과로 남겼습니다.

### 121강 메모: 글 상세보기를 로그인 필수로 바꿨다가 원상복구 (코드 커밋 없음)

선언적 인가가 얼마나 쉬운지 보여 주는 실험입니다. `SecurityConfig`의 허용 목록에서 한 줄만 지웠습니다.

```java
.requestMatchers(
        HttpMethod.GET,
        "/api/*/posts",
        "/api/*/posts/{id:\\d+}",   // ← 이 줄만 지움
        "/api/*/posts/{postId:\\d+}/comments",
        "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
).permitAll()
```

- 컨트롤러는 한 글자도 고치지 않았는데, `GET /api/v1/posts/1`이 [`/api/*/**` → `authenticated()`] 규칙으로 내려가 **로그인 필수**가 됐습니다.
- 테스트는 2개가 실패했습니다. 둘 다 인증 정보 없이 글 상세를 부르는 테스트입니다.

```
ApiV1PostControllerTest > 글 단건조회 FAILED
    java.lang.AssertionError: No handler
ApiV1PostControllerTest > 글 단건조회, 404 FAILED
    java.lang.AssertionError: No handler
39 tests completed, 2 failed
```

- Swagger에서 확인한 결과입니다.

Authorize 없이 `GET /api/v1/posts/1`: 401 `401-1 로그인 후 이용해주세요.`

![121 익명](docs/images/008-121-post-anon.png)

`user1`로 Authorize하고 `GET /api/v1/posts/1`: 200

![121 user1](docs/images/008-121-post-user1.png)

- 확인한 뒤 그 줄을 다시 넣어 원상복구했습니다(참고 코드도 121-2 커밋에서 원상복구). 글 상세는 공개 API여야 하기 때문입니다.
- 핵심: "어떤 API가 로그인이 필요한가"를 **`SecurityConfig` 한 곳에서** 한눈에 보고, 한 줄로 바꿀 수 있습니다. 컨트롤러마다 흩어져 있던 전과 비교하면 관리가 훨씬 쉽습니다.

### 왜 바꾸나 (122강)

- 지금 인증은 **두 번** 일어납니다.
  1. `CustomAuthenticationFilter`가 `apiKey`·`accessToken`으로 회원을 알아냄(practiceSecurity5 커밋 015)
  2. 컨트롤러가 `rq.getActor()`를 부르면, 그 안에서 **똑같은 일을 처음부터 다시** 함(헤더·쿠키 읽기 → 토큰 해석 → 필요하면 DB 조회 → 필요하면 토큰 재발급)
- 두 번 하면 생기는 문제
  - 토큰이 만료된 요청은 DB 조회와 토큰 재발급도 두 번 합니다. practiceSecurity5 커밋 015에서 본 "`Set-Cookie: accessToken`이 2번 내려오는" 현상이 이것입니다.
  - 같은 인증 코드가 두 곳에 있어서, 인증 방식을 바꾸면 두 곳을 똑같이 고쳐야 합니다.
- 커밋 007부터 로그인이 필요한 API는 시큐리티가 입구에서 막으므로, 컨트롤러에 도착한 요청은 **이미 필터가 인증을 끝낸 요청**입니다. 다시 할 이유가 없습니다.
- 그래서 필터가 알아낸 회원을 `Rq`에 넣어 두고(`rq.setActor(member)`), `rq.getActor()`는 그것을 **꺼내 주기만** 하도록 바꿉니다.

**왜 `@RequestScope`가 꼭 필요해지나**

- 전의 `Rq`는 필드에 요청마다 다른 값을 저장하지 않았습니다. `getActor()`가 부를 때마다 계산해서 돌려줬을 뿐입니다.
- 이제 `actor`라는 **필드에 이번 요청의 회원을 저장**합니다. 이 필드는 요청마다 달라야 합니다.
- `@Component`만 있으면 스프링은 `Rq` 객체를 앱 전체에서 **하나만**(싱글톤) 만듭니다. 그러면 user1의 요청이 넣은 `actor`를 동시에 처리 중인 user2의 요청이 읽을 수 있습니다. 남의 이름으로 글이 써지는 심각한 문제입니다.
- `@RequestScope`를 붙이면 **요청마다 새 `Rq` 객체**가 만들어지고 요청이 끝나면 버려집니다(practiceSecurity2 31~32강). 그래서 `actor`가 다른 요청과 섞이지 않습니다.
- 필터와 컨트롤러는 싱글톤인데 어떻게 요청마다 다른 `Rq`를 쓰나: 둘에게 주입되는 것은 진짜 `Rq`가 아니라 **프록시**(대리 객체)입니다. 프록시는 메서드가 불릴 때마다 "지금 처리 중인 요청의 `Rq`"를 찾아 연결해 줍니다. 그래서 필터가 `setActor`한 그 `Rq`를 같은 요청의 컨트롤러가 `getActor`로 읽습니다.

### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 파일 기준입니다.

**`Rq.java`**: import

- 왜 바뀌었나: 인증 로직을 지우면서 거기서만 쓰던 것들이 빠지고, 새로 쓰는 애너테이션 세 개가 들어왔습니다.

전 (007):

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.domain.member.member.service.MemberService;
 5  import com.back.global.exception.ServiceException;
 6  import jakarta.servlet.http.Cookie;
 7  import jakarta.servlet.http.HttpServletRequest;
 8  import jakarta.servlet.http.HttpServletResponse;
 9  import lombok.RequiredArgsConstructor;
10  import org.springframework.stereotype.Component;
11
12  import java.util.Arrays;
13  import java.util.Map;
14  import java.util.Optional;
```

후 (008):

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import jakarta.servlet.http.Cookie;
 5  import jakarta.servlet.http.HttpServletRequest;
 6  import jakarta.servlet.http.HttpServletResponse;
 7  import lombok.Getter;
 8  import lombok.RequiredArgsConstructor;
 9  import lombok.Setter;
10  import org.springframework.stereotype.Component;
11  import org.springframework.web.context.annotation.RequestScope;
12
13  import java.util.Arrays;
14  import java.util.Optional;
```

- 빠진 것
  - 전의 **[4]** `MemberService`: 토큰 해석·DB 조회·토큰 발급에 쓰던 의존성입니다. 그 일을 필터가 하므로 `Rq`는 더 이상 회원 서비스를 알 필요가 없습니다.
  - 전의 **[5]** `ServiceException`: `401-1`, `401-2`, `401-3`을 던지던 곳이 모두 지워졌습니다. 이 예외들은 이제 필터(`401-2`, `401-3`)와 시큐리티(`401-1`)가 냅니다.
  - 전의 **[13]** `Map`: 토큰 내용(payload)을 받던 타입입니다. 토큰 해석 코드가 빠지면서 필요 없어졌습니다.
- 남은 것: **[3]** `Member`는 새 필드 `actor`의 타입으로 계속 씁니다. **[4~6]** `Cookie`, 요청·응답은 아래의 헤더·쿠키 메서드가 계속 씁니다.
- 들어온 것: **[7]** `@Getter`, **[9]** `@Setter`는 `actor` 필드에, **[11]** `@RequestScope`는 클래스에 붙입니다.

**`Rq.java`**: 클래스 선언과 필드

- 왜 바뀌었나: 위 "왜 `@RequestScope`가 꼭 필요해지나" 그대로입니다. 그리고 `MemberService` 필드는 위 import와 같은 이유로 빠집니다.

전 (007):

```java
16  @Component
17  @RequiredArgsConstructor
18  public class Rq {
19      private final MemberService memberService;
20      private final HttpServletRequest req;
21      private final HttpServletResponse resp;
```

후 (008):

```java
16  @RequestScope
17  @Component
18  @RequiredArgsConstructor
19  public class Rq {
20      private final HttpServletRequest req;
21      private final HttpServletResponse resp;
22
23      @Getter
24      @Setter
25      private Member actor;
```

- **[16]** 추가된 줄입니다. 요청마다 새 `Rq`를 만들게 합니다. 없으면 `actor` 필드를 모든 요청이 함께 쓰게 됩니다.
- 전의 **[19]** `MemberService` 필드를 지웠습니다. `@RequiredArgsConstructor`가 만드는 생성자에서도 자동으로 빠집니다.
  - 부수 효과로 `Rq → MemberService` 의존이 끊깁니다. practiceSecurity5 커밋 013의 순환 참조 고리(`필터 → Rq → MemberService → …`) 중 한 칸이 아예 없어진 셈입니다.
- **[23~25]** 추가된 필드입니다. 이번 요청을 보낸 회원입니다.
  - `final`이 아닌 이유: 객체가 만들어질 때(요청 시작)는 아직 누구인지 모르고, 필터가 인증한 **뒤에** 넣기 때문입니다. 그래서 생성자가 아니라 setter로 받습니다.
  - **[23]** `@Getter`가 `getActor()`를 만듭니다. 메서드 이름이 전과 같아서 `rq.getActor()`를 부르던 컨트롤러 7곳을 **한 줄도 고치지 않아도** 됩니다.
  - **[24]** `@Setter`가 `setActor(Member)`를 만듭니다. 필터가 부릅니다.
  - 인증 정보 없이 온 요청(글 목록 등 공개 API)에서는 필터가 [123]까지 가지 않으므로 `actor`는 `null`입니다. 공개 API의 컨트롤러는 `getActor()`를 부르지 않으므로 문제없습니다.

**`Rq.java`**: `getActor()` 메서드

- 왜 빠졌나: 이 메서드가 하던 일(헤더·쿠키에서 인증 정보 꺼내기 → 형식 검사 → 토큰 해석 → DB 조회 → 토큰 재발급)은 `CustomAuthenticationFilter.work()`가 **같은 순서로 똑같이** 하고 있습니다. 컨트롤러에 도착하기 전에 이미 끝난 일을 다시 하는 코드라서 통째로 지우고, 결과만 [23~25]의 필드로 받습니다.

전 (007):

```java
23      public Member getActor() {
24          String apiKey;
25          String accessToken;
26
27          String headerAuthorization = getHeader("Authorization", "");
28
29          if (!headerAuthorization.isBlank()) {
30              if (!headerAuthorization.startsWith("Bearer "))
31                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
32
33              String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);
34
35              apiKey = headerAuthorizationBits[1];
36              accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";
37          } else {
38              apiKey = getCookieValue("apiKey", "");
39              accessToken = getCookieValue("accessToken", "");
40          }
41
42          if (apiKey.isBlank())
43              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
44
45          Member member = null;
46          boolean isAccessTokenExists = !accessToken.isBlank();
47          boolean isAccessTokenValid = false;
48
49          if (isAccessTokenExists) {
50              Map<String, Object> payload = memberService.payload(accessToken);
51
52              if (payload != null) {
53                  int id = (int) payload.get("id");
54                  String username = (String) payload.get("username");
55                  String name = (String) payload.get("name");
56
57                  member = new Member(id, username, name);
58
59                  isAccessTokenValid = true;
60              }
61          }
62
63          if (member == null) {
64              member = memberService
65                      .findByApiKey(apiKey)
66                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
67          }
68
69          if (isAccessTokenExists && !isAccessTokenValid) {
70              String actorAccessToken = memberService.genAccessToken(member);
71
72              setCookie("accessToken", actorAccessToken);
73              setHeader("Authorization", actorAccessToken);
74          }
75
76          return member;
77      }
78
```

후 (008): 없음. [23~25]의 `actor` 필드와 `@Getter`가 대신합니다.

- 전의 **[23~78]** 전부를 지웠습니다. 각 부분이 지금 어디서 처리되는지입니다.

| 지운 부분(전) | 하던 일 | 이제 하는 곳 |
|---|---|---|
| [27~40] | 헤더 또는 쿠키에서 `apiKey`, `accessToken` 꺼내기 | 필터 `work()`의 같은 코드 |
| [30~31] | `Bearer` 형식이 아니면 `401-2` | 필터(예외를 필터가 잡아 응답) |
| [42~43] | `apiKey`가 없으면 `401-1` | 시큐리티의 `authenticated()` + `authenticationEntryPoint`(커밋 005, 007) |
| [45~61] | 토큰이 유효하면 DB 없이 `Member` 생성 | 필터 |
| [63~67] | 아니면 `apiKey`로 DB 조회, 없으면 `401-3` | 필터 |
| [69~74] | 토큰이 무효였으면 재발급 | 필터 |
| [76] | 회원 돌려주기 | `@Getter`가 만든 `getActor()` |

- 아래쪽 `getHeader`, `setHeader`, `getCookieValue`, `setCookie`, `deleteCookie`는 그대로입니다. 필터와 로그인·로그아웃이 계속 씁니다.

**`CustomAuthenticationFilter.java`**: 인증 결과를 `Rq`에 넣기

- 왜 추가했나: `Rq.getActor()`가 더 이상 직접 계산하지 않으므로, 누군가 값을 넣어 줘야 합니다. 인증을 하는 곳이 이 필터이므로 인증이 끝난 바로 이 자리에서 넣습니다.

전 (007):

```java
116          if (isAccessTokenExists && !isAccessTokenValid) {
117              String actorAccessToken = memberService.genAccessToken(member);
118
119              rq.setCookie("accessToken", actorAccessToken);
120              rq.setHeader("Authorization", actorAccessToken);
121          }
122
123          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
```

후 (008):

```java
116          if (isAccessTokenExists && !isAccessTokenValid) {
117              String actorAccessToken = memberService.genAccessToken(member);
118
119              rq.setCookie("accessToken", actorAccessToken);
120              rq.setHeader("Authorization", actorAccessToken);
121          }
122
123          rq.setActor(member);
124
125          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
```

- **[123]** 추가된 줄입니다. 인증한 회원을 이번 요청의 `Rq`에 넣습니다.
  - 위치가 여기인 이유: 이 줄에 오는 요청은 인증에 **성공한** 요청뿐입니다. 인증 정보가 없으면 위에서 `return`했고, `apiKey`가 틀리면 `401-3`으로 끝났습니다.
  - 시큐리티에 넣는 정보(`SecurityContext`, 커밋 002)와 우리 코드가 쓰는 정보(`Rq.actor`)를 같은 자리에서 같은 `member`로 채우므로 둘이 어긋날 일이 없습니다.
- **[124]** 빈 줄입니다.
- **[125]** 그대로입니다(2줄 밀림).

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 컨트롤러는 같은 `rq.getActor()`를 부르고 같은 회원을 받으므로 응답이 바뀌지 않습니다.

**실제 서버에서 확인한 것**

| 요청 | 결과 |
|---|---|
| `GET /api/v1/members/me` + `Bearer user1` | 200, user1(id 3) |
| `GET /api/v1/members/me` + `Bearer user1 wrong-token` | 200, `Set-Cookie: accessToken=…` **1번**(전에는 2번), `Authorization` 응답 헤더 |
| `POST /api/v1/posts` + `Bearer user1` | 201 |
| `GET /api/v1/members/me` + `Bearer user2` (user1 요청 직후) | 200, user2(id 4). 앞 요청의 `actor`가 남아 있지 않음 |
| `GET /api/v1/adm/members` + `Bearer admin` | 200 |
| `GET /api/v1/members/me` (인증 정보 없음) | 401-1 |
| `GET /api/v1/posts/1` (인증 정보 없음) | 200 |

- 둘째 줄이 이번 커밋의 눈에 보이는 효과입니다. 토큰 재발급이 필터에서 한 번만 일어납니다.

**결과 화면**: 122강은 API 응답이 바뀌지 않아 diff를 캡처했습니다.

![008 diff](docs/images/008-diff.png)

### 확인 질문과 답

- Q. `@RequestScope`를 빼면 어떻게 되나요?
  - A. `Rq`가 앱 전체에 하나만 생기고, `actor` 필드를 모든 요청이 공유합니다. user1의 요청을 처리하는 도중 user2의 요청이 들어와 `setActor`하면, user1의 컨트롤러가 `getActor()`로 user2를 받을 수 있습니다. 요청이 하나씩 오는 테스트에서는 잘 드러나지 않아서 더 위험합니다.
- Q. 필터는 싱글톤인데 `@RequestScope`인 `Rq`를 어떻게 주입받나요?
  - A. 필터가 받는 것은 `Rq` 프록시입니다. 프록시는 메서드가 불릴 때 "지금 요청의 `Rq`"를 찾아 그쪽으로 넘겨 줍니다. 그래서 필터의 `rq.setActor()`와 컨트롤러의 `rq.getActor()`가 같은 요청이면 같은 `Rq` 객체를 봅니다.
- Q. 컨트롤러 코드를 하나도 안 고쳤는데 어떻게 동작하나요?
  - A. `@Getter`가 만드는 메서드 이름이 `getActor()`라서, 전의 메서드와 이름·반환 타입이 같습니다. 부르는 쪽은 안에서 계산하는지 필드를 꺼내는지 알 필요가 없습니다.
- Q. 그러면 `SecurityContext`와 `Rq.actor`에 같은 회원이 두 번 저장되는 것 아닌가요?
  - A. 맞습니다. 그래서 다음 123강에서는 `Rq.actor` 필드를 다시 없애고, `getActor()`가 `SecurityContext`의 `SecurityUser`(커밋 003에서 `id`, `name`을 담아 둔 것)로부터 `Member`를 만들어 돌려주게 바꿉니다. 이 저장소의 범위는 122강까지라 여기서 멈춥니다.
