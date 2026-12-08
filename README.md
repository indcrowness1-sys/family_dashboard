# 우리집 가족 대시보드

화성시 청계동 가족용 대시보드 (단일 HTML). GitHub Pages로 배포됩니다.

- 대시보드: https://indcrowness1-sys.github.io/family_dashboard/
- 데이터 동기화: Firebase Firestore (`dashboards/mso_house_03190218`) 실시간 동기화, 기기별 캐시는 localStorage

## 화면

| 탭 | 내용 |
| --- | --- |
| 🏠 가족 대시보드 | 가족 달력, 구성원, 날씨·대기질, 가족 메모, 유준·서영의 오늘의 미션과 주간 달성 리포트 |
| 🌍 여행 지도 | MapLibre GL 3D 지구본 + OpenFreeMap 벡터 지도(2D 전환·지명/도로 확대), 가족 여행 기록·사진·상세 카드 |

- 여행 지도는 인터넷이 필요하며, 지도 타일을 못 불러오면 기본 Canvas 지구본으로 자동 대체됩니다.
- 여행 기록은 `dashboards/mso_house_03190218_travels`, 잠금 설정(PIN 해시)은 `dashboards/mso_house_03190218_settings` 문서에 저장됩니다. Firestore가 막히면 기기(localStorage)에 저장하고 상단 뱃지가 그 상태를 알려 줍니다.
- 상단 `🌍 여행 지도 ON/OFF` 스위치로 여행 지도 탭을 숨기거나 다시 켤 수 있습니다. 스위치를 바꿀 때마다 패스워드를 묻고, 기본 패스워드는 `0000`이며 `🔒 보안 설정`에서 가족 PIN을 정하면 그 PIN으로 확인합니다. 스위치 상태는 설정 문서의 `travelMap.enabled`에 저장돼 기기 간에 함께 유지됩니다.

## 수정·배포

`work/family-dashboard/index.html`을 고쳐 `main`에 푸시하면 Pages(main / root)가 다시 빌드됩니다.
여행 지도 부분은 `work/family-dashboard-travel/build.py`(패치 조각)로 만들며, 이 저장소의 `index.html`은 그 결과물입니다.
