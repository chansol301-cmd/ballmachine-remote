# pusun-smart-remote

PUSUN PT-Smart Pro 테니스 볼머신을 휴대폰(아이폰·안드로이드) 브라우저에서 Web Bluetooth로 조종하는 웹앱.

- 아이폰: 무료 앱 **Bluefy**에서 열기 (Safari는 Web Bluetooth 미지원)
- 안드로이드: **Chrome**에서 열기
- HTTPS(GitHub Pages)에서만 동작

## 현재 단계: 1단계 연결 시험판 (`index.html`)
기기 검색·연결, 서비스·특성 목록, 배터리 조회, 최저 속도 공 1개/5개 발사, 정지(2번 전송), 통신 기록(hex) 복사.

## 프로토콜 출처
명령 형식 정보는 [vagedis74/pusun-web](https://github.com/vagedis74/pusun-web)의 README와
`src/protocol.rs`에 정리된 사실(PT-9001, 공식 안드로이드 앱 v2.3 분석)을 참고해 새로 작성했다.
코드는 복사하지 않았다. PT-Smart Pro에서의 동작은 실기 시험으로 확인 중이다.

## 안전
- 공장·숨은 설정 명령은 구현하지 않는다.
- 정지 버튼은 항상 화면 아래에 보이고, 정지 명령은 2번 보낸다.
- 시험은 최저 속도, 공 5~10개부터.
- API 키 등 비밀값은 저장소에 넣지 않는다.
