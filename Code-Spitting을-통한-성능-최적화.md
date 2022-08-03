# Code Spitting

## ❗ 코드 Spitting을 통한 성능 개선 필요 ❗

![로더블 적용전](https://user-images.githubusercontent.com/105061868/182553453-fbd48fde-f660-4772-9479-bc7729ec5b95.png)
***
&nbsp;
### 1. 이미지 최소화의 필요성과 개선
- 로비 화면에서 페이지 네이션을 구현 하던 중 페이지를 로드하는 시간이 너무 오래 걸려서 무언가 문제가 있다고 생각.
  - 먼저 프론트에서 요청 api와 페이로드를 확인했고 백엔드에서 서버에서 처리하는 시간이 긴건지 확인 했다. 백엔드 쪽에서
도 프론트 쪽에서도 코드 상 문제가 없었다.

▶ 다른 요인을 찾던중 용량이 특출나게 큰 배경화면 파일이 존재한다는 걸 확인 

&nbsp;
&nbsp;

**★★ 이미지가 깨지는 걸 방지하기 위해 svg을 사용했으나 용량의 최적화의 필요성을 느낌**
- svg => png 파일로 변환시켜 이미지 용량 축소 
- png => webp  png에서 더 최적화가 가능 webp로 변경( ex 412KB => 64KB로 5~6 배의 용량 차이가 난다는 걸 깨달음 )

&nbsp;
&nbsp;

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
&nbsp;
&nbsp;
### 👍 loadable, 이미지 최소화 적용 후 👍
![로더블 적용후](https://user-images.githubusercontent.com/105061868/182557699-1775a2be-be6b-4635-bd2f-162ce3677f89.png)
***
&nbsp;
&nbsp;
## ❗ 접근성, 권장사항 개선 필요 ❗
&nbsp;
&nbsp;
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
&nbsp;
&nbsp;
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
 
### 👍 접근성, 권장사항 개선 후 👍
![adddd](https://user-images.githubusercontent.com/105061868/182559726-c8067b5a-d9d9-464f-ad2c-302c2008c3b9.png)

***
# ▶ 이론 정리 ◀
 
## ❓ Code Spitting 이란 ?

- 앱의 규모가 커짐에 따라 Bundling 되어 제공되는 파일의 사이즈도 커지게 됨으로써 앱의 로딩 속도가 느려지게 된다.
이러한 문제를 해결하기 위해 Code Splitting을 적용하여 현재 필요한 모듈만 로딩(lazy-load) 되도록 하여 성능을 향상시킬 수 있다.
---
![image](https://user-images.githubusercontent.com/105061868/182561453-4c2ff343-2d9c-456b-93d9-e9f6dceaf70c.png)
&nbsp;

### ★ Code Splitting in React 
React에서 Code Splitting을 적용하기 위해서는 React 16.6.0+버전을 사용하는 경우 React.lazy 또는 Loadable Component를 사용할 수 있다.
&nbsp;
&nbsp;
### ★ React.lazy VS Lodable
![image](https://user-images.githubusercontent.com/105061868/182562232-23605b88-a2d4-4e07-b185-d05d1277b42e.png)
***
📄 참고 문헌
[(React) code spitting을 이용하여 파일 최적화 하기](https://gloriajun.github.io/frontend/2019/04/11/react-code-splitting.html)
