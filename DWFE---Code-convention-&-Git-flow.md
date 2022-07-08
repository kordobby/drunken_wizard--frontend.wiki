# Code Convention
### 폴더 구조
- page : Route page 컴포넌트만 작성
- components
  - 각 기능별 컴포넌트 폴더 생성
  - 폴더 내부에는 스타일 컴포넌트 모아놓는 파일 1개와 기타 컴포넌트들
- shared : Cookie, kakao url
- api : core, apis
- hooks : 커스텀 훅들
- elem : 가장 작은 단위의 컴포넌트 (button, input 등)
- image : 이미지 파일
- redux : config module folder
- public : Images

### Components
- Components 폴더 구조
 : [ Components ] > [ "기능명"Components ] > UserStyled.tsx - "컴포넌트명".tsx
- import 순서 : 패키지 > 인터페이스 > 모듈 > hooks > 컴포넌트 > CSS
- components 내부 로직파트 코드 작성 순서 : useState > useRef > dispatch > navigate > useSelector > 추가설정

### CSS rule
- 색상은 globalStyle에 정해진 생상만 사용
```css
:root {
  --orange : #000000;
}
```
- CSS 코드 작성 순서
```javascript
import styled from 'styled-components';
import flex from './flex';

const Component = styled.div`
  position : ###;
  display : ###;
  #{flex({direction: '###'})};
  margin : ###;
  padding : ###;
  width : ###;
  height : ###;
  // etc...
```

### Redux
- 미들웨어 함수명 시작은 __
- toolkit 사용
- axios 사용
- CRUD 순서로 작성

# Git Flow
### git commit
- 의미없는 주석 및 console.log 삭제 후 commit
- 지정된 commit msg 사용
  - fix . message : 예상치 못한 에러, 버그 수정
  - edit : 작성된 코드를 수정할 때
  - add . message : CSS, 컴포넌트 추가
  - update . message : 전반적인 build up
  - delete . message : 파일 삭제
  - move . message : 경로 이동
  - merge . message : 병합 메세지
  - tempSave : 현재 작업중이지만 작업진행사항을 저장하고자 중간에 저장할 때

### conflict 해결
- 하루 시작 시 오늘 본인이 작성할 file명 공유
- 코딩 중 추가로 건드리게 되는 공용 file 있을 시 [ 시작 / 완료 ] 시점 공유
- 추가 라이브러리 설치 시 공유
- yarn 사용