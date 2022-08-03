# Code Spitting

### 코드 Spitting을 통한 성능 개선 필요 

![로더블 적용전](https://user-images.githubusercontent.com/105061868/182553453-fbd48fde-f660-4772-9479-bc7729ec5b95.png)
***

### 1. 이미지 최소화
- background 이미지를 넣은 후 화면 렌더링이 눈에 띄게 느려진 걸 확인 
  - 체크 해보니 용량이 특출나게 큰 파일이 존재한다는 걸 확인

- png => webp 파일로 변환시켜 이미지 용량 축소 ( 412KB => 64KB로 5~6 배의 용량 차이가 난다는 걸 깨달음 )



### 2. react-loadable 라이브러리 사용
- 페이지 단위 컴포넌트를 불러올 시, code Splitting을 이용해 컴포넌트를 렌더링 시점에 비동기적으로 불러오게함.
```javascript
import loadable from "@loadable/component";

const SignUp = loadable(() => import("./pages/SignUp"));
const Login = loadable(() => import("./pages/Login"));
const Lobby = loadable(() => import("./pages/Lobby"));
const KakaoRedirect = loadable(() => import("./pages/KakaoRedirect"));
const Ingame = loadable(() => import("./pages/Ingame"));

...
```
[상세페이지 가기](https://github.com/kordobby/drunken_wizard--frontend/blob/main/src/App.tsx)

### ▶ loadable, 이미지 최소화 적용 후
![로더블 적용후](https://user-images.githubusercontent.com/105061868/182557699-1775a2be-be6b-4635-bd2f-162ce3677f89.png)
***


### 접근성, 권장사항 개선 필요 

### 1. react-helmet 적용
```javascript
import { Helmet, HelmetProvider } from "react-helmet-async";
...
<HelmetProvider>
   <Helmet>
      <title>Welcome! Drunken Wizard</title>
   </Helmet>
</HelmetProvider>

...
```
[상세페이지 가기](https://github.com/kordobby/drunken_wizard--frontend/blob/main/src/pages/Splash.tsx)



### 2. img tag (alt='?' , rel='preload') 설정

```javascript
...
 <LogLogo
              top={5.729}
              bottom={4.6875}
              alt="logo"
              rel="preload"
            ></LogLogo>
...
```
### ▶ 접근성, 권장사항 
![adddd](https://user-images.githubusercontent.com/105061868/182559726-c8067b5a-d9d9-464f-ad2c-302c2008c3b9.png)
개선 후
***
▶ 이론 정리 ◀
 
### Code Spitting 이란 ?
