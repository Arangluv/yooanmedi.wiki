프로젝트는 FSD(Feature Sliced Design)아키텍쳐를 따릅니다.
`widgets` layer는 두지않고, 클라이언트의 유즈케이스는 features layer에 위치시킵니다.

<br/>

### Feature layer

어플리케이션에서 클라이언트 유즈케이스가 실행되는 레이어입니다.

실행을 책임지는 객체의 이름은 `Command`로 통일하며 public API로 execute만 노출합니다.

