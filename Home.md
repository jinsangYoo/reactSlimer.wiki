- NHN DATA 분석시스템으로 로그 전송을 목적으로 하는 library 입니다.
- [npm](https://www.npmjs.com/) 에 MIT 라이센스로 등록된 패키지들를 활용해 typescript 로 제작된 library 입니다.
  - 이후 가이드에서는 library 를 SDK 로 통칭합니다.

## 사용 가능 환경

- react-native 기반 앱
- **네트워크 연결 필수**(오프라인 사용 불가)

## SDK 내부에서 사용하는 패키지(dependencies)

- "[@react-native-async-storage/async-storage](https://www.npmjs.com/package/@react-native-async-storage/async-storage)": "1.x"
- "[@react-native-community/netinfo](https://www.npmjs.com/package/@react-native-community/netinfo)": "9.x"
- "[@sparkfabrik/react-native-idfa-aaid](https://www.npmjs.com/package/@sparkfabrik/react-native-idfa-aaid)": "^1.0.1"
- "[axios](https://www.npmjs.com/package/axios)": "^1.3.3"
- "[events](https://www.npmjs.com/package/events)": "^3.3.0"
- "[react-native-device-info](https://www.npmjs.com/package/react-native-device-info)": "^8.4.9"

## 방화벽 설정(필수)

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - https://policy.acecounter.com
  - https://gmb.acecounter.com/mac
  - https://cr.acecounter.com/Mobile
