### Flutter 시작하기
- 플루터 공식 홈페이지에 가서 Flutter 를 받는다.
- 이후 flutter doctor 를 실행하여 필요하다고 하는 것을 모조리 다운받는다.
- Xcode 는 되도록이면 직접 받아서 설치하자 app Store 에서 설치하면 중간중간 멈추기도 하고 난리난다. flutter doctor 에서 Xcode 설치 체크는 Application 폴더에 Xcode 라는 파일이 있는 것으로 체크하는 것 같다. 
- android studio 를 다운받아서 여기서 이것저것 설치하자. 기본 path 는 Library/Android 이다. 혹시나 flutter config 로 path 값 재설정 할때는 ./ 로 시작하면 안되고 반드시 /Users/[user_name]/... 이런식으로 완벽한 절대경로를 입력해줘야 정상적으로 찾아간다.
- android sdkmanager 와 avdmanager 를 통해 설치가 안되어있다고 하는 것들을 다 설치해준다.

### 각종 생성자.
참조 : https://nomad-programmer.tistory.com/264
- 결과적으로 C++ 에서 지원하는 초기화 리스트가 있고, const 생성자는 동일한 인스턴스를 내어주는 것 (마치 싱글톤처럼)

### Key
참조 : https://nsinc.tistory.com/214

### required, @required
참조 : https://stackoverflow.com/questions/67642000/what-is-
the-difference-between-required-and-required-in-flutter-what-is-the-di
참조 : https://devmemory.tistory.com/52

- 요약하자면, dart 에서는 string? 이런식으로 쓰면 null 이 들어올수 있다는 뜻이였는데,
2버전 이전에는 @required string? 뭐 이런식으로 썼나보다. 근데 이래바짜 null 체크를 컴파일러가 했었는데, 2버전부터는 required 로 해주면 널체크를 컴파일러가 더이상 하지 않고, 확실시 해주는 것 같다. 한마디로 더 좋다는 소리 위 참조에서는 모든 @required 를 required 로 바꾸는 것이 권장되는 듯 하다.

### lifecycle (stateful widget)
참조 : https://dev-yakuza.posstree.com/ko/flutter/widget/lifecycle/

