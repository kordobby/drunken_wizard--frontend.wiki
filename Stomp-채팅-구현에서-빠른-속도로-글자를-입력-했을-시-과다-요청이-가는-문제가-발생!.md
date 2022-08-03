- Stomp 채팅 구현에서 빠른 속도로 글자를 입력 했을 시 과다 요청이 가는 문제가 발생!

### 🚫 문제 상황 🚫
- 채팅을 천천히 입력 했을 때는 괜찮지만 빠른 속도로 입력했을 때 에러가 발생!
---

### 🔎 문제 접근 🔎
-  1. onChange 때문에 과다 요청이 가는 상황인 것 같아 useCallback 을 사용해서 해결 시도!
  -  useCallback의 dependency에 여러 값을 넣으면서 시험해봤으나 실패.
-  2. dependency에 useState를 사용 해서 채팅 시 변하는 값을 넣어 봤으나 실패.

- ▶ useCallback 말고 다른 방법은 없을까 고민, input chage event 에서 글자 하나를 칠 때마다  과다 요청이 가는 오류가 발생 한다는 점에서 생각을 바꿔서 useRef사용 해보자! 라는 생각에 도달. 
---
### 👍 해결 방법 👍

- ▶ useRef 사용 후 해결 !

```javascript
...
const iptRef = useRef<any>("");
...
<Input
  type="text"
  ref={iptRef}
  placeholder="채팅을 시작하세요."
  onKeyDown={(e: React.KeyboardEvent<HTMLInputElement>) => {
    if (iptRef.current.value !== "" && e.key === "Enter") {
       sendMessage();
       iptRef.current.value = "";
    }
  }}
></Input>

```
- [상세코드 바로가기(234 - 244 line)](https://github.com/kordobby/drunken_wizard--frontend/blob/main/src/Components/LobbyComponents/LobbyChat.tsx)
---

