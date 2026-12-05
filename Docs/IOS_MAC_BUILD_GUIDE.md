# iPhone 설치 준비 안내 (Mac 필요)

이전 버전에서 제공된 Xcode 프로젝트를 이용해 본인의 iPhone에서 실행하는 방법입니다. **서명된 설치용 IPA가 아니며, 실제 iPhone 설치와 최신 Android 버전과의 호환성은 확인되지 않았습니다.**

## 준비하기

1. [릴리스 목록](https://github.com/kimjae134679/PhoneLoL_02/releases)에서 iOS Xcode ZIP이 포함된 버전을 확인합니다.
2. Mac에 Xcode를 설치합니다.
3. 압축을 풀고 `Unity-iPhone.xcodeproj`를 엽니다. 이미 생성된 프로젝트를 이용한다면 Unity를 다시 설치할 필요는 없습니다.

## 본인의 iPhone에서 실행하기

1. Xcode의 대상 설정에서 **Signing & Capabilities**를 열고 **Automatically manage signing**을 활성화합니다.
2. 본인의 Apple 개발 팀을 선택합니다. 서명 식별자가 중복되면 본인에게 고유한 값으로 변경합니다.
3. iPhone을 연결한 뒤 실행 대상으로 선택하고 **Run**을 누릅니다.
4. 기기에서 요청하는 개발자 모드와 신뢰 설정을 완료합니다.

무료 개인 개발 팀의 기기 테스트와 일반 배포 권한은 다릅니다. [Apple 개발자 계정 안내](https://developer.apple.com/help/account/basics/about-your-developer-account)를 확인하세요.

## IPA 내보내기

본인 계정에서 허용되는 경우 Xcode에서 **Product → Archive**를 선택하고 Organizer의 **Distribute App**에서 지원되는 배포 방식으로 내보냅니다. IPA 파일 하나가 모든 iPhone에 설치되는 것은 아닙니다. [Apple 공식 내보내기 안내](https://help.apple.com/xcode/mac/current/en.lproj/dev23ea8b877.html).

## 주의사항

- 이전 iOS 프로젝트는 최신 Android 버전과 동일한 버전이 아닐 수 있습니다.
- 개인 서명키, 인증서, 비밀번호, 계정 정보는 게시판이나 스크린샷에 올리지 마세요.
- 출처가 불분명한 재배포 파일은 이용하지 마세요.
- 실행 도구의 권한 오류가 발생하면 압축 해제 과정에서 실행 권한이 보존되었는지 확인하세요.
