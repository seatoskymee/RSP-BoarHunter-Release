# RSP BoarHunter

EasyN IP 카메라와 연동되는 **멧돼지 감지 안드로이드 앱**.

산간/농경지에 설치된 IP 카메라 영상을 실시간으로 분석하여 멧돼지를
탐지하고, 향후 단계에서 릴레이 신호로 포획 그물을 자동 작동시킨다.

---

## 📥 다운로드

### 최신 버전 (고정 URL)

[![Latest APK](https://img.shields.io/badge/APK-Download_Latest-2E7D32?style=for-the-badge&logo=android)](https://github.com/seatoskymee/RSP-BoarHunter-Release/releases/latest/download/RSPBoarHunter_latest.apk)

```
https://github.com/seatoskymee/RSP-BoarHunter-Release/releases/latest/download/RSPBoarHunter_latest.apk
```

> 위 URL은 버전이 올라가도 **변하지 않습니다** — 앱 내부 자동 업데이트가 사용하는 고정 링크입니다.

### 모든 버전 보기

[Releases 페이지](https://github.com/seatoskymee/RSP-BoarHunter-Release/releases)

---

## 🚀 주요 기능

### 현재 (Phase 1)
- ✅ **EasyN/HiChip RTSP 라이브 뷰** — 10가지 흔한 URL 패턴 프리셋 내장
- ✅ **TCP / UDP 전송 토글** — 산간 NAT 환경 대응
- ✅ **자격증명 보안 저장** — EncryptedSharedPreferences로 카메라 비밀번호 암호화
- ✅ **앱 시작 시 자동 업데이트 확인** — 새 버전 발견 시 다운로드 → 자동 설치
- ✅ **사설망 cleartext 허용** — 192.168.x.x / 10.x.x.x / 172.16.x.x

### 예정 (Phase 2~)
- ⏳ YOLOv8n TFLite 멧돼지 객체 감지
- ⏳ 바운딩박스 오버레이 + ROI 설정
- ⏳ 다중 검증(연속 N프레임, 사람/차량 제외) 판정 로직
- ⏳ MQTT / BLE 릴레이 트리거 연동
- ⏳ Foreground Service 24/7 무인 감시
- ⏳ FCM 푸시 알림 + 이벤트 영상 자동 저장

---

## 📱 시스템 요구사항

| 항목 | 사양 |
|---|---|
| Android | 8.0 (API 26) 이상 |
| 권장 환경 | Android 10+ (Scoped Storage 안정) |
| 메모리 | 2GB RAM 이상 |
| 네트워크 | 카메라와 동일 Wi-Fi 또는 NVR/공유기 경유 |

---

## ⚙️ 설치 방법

### 첫 설치
1. 위 **Download Latest** 버튼으로 APK 다운로드
2. 설정 → 보안 → **알 수 없는 앱 설치 허용**
3. APK 파일 터치 → 설치

### 자동 업데이트
앱 시작 시 새 버전이 있으면 다이얼로그가 표시되어 자동으로 다운로드/설치됩니다.
별도 작업 불필요.

---

## 🛠 사용 방법

1. 앱 실행
2. **카메라 IP** (예: `192.168.0.10`), **사용자**(`admin`), **비밀번호** 입력
3. **EasyN 경로 프리셋 선택** 버튼 → 보유 카메라 모델에 맞는 경로 선택
   - HiChip 칩셋 → `/11` (메인) 또는 `/12` (서브)
   - ONVIF 호환 → `/onvif1`
4. **연결 (라이브 뷰)** 터치 → 가로 화면으로 영상 재생
5. 영상이 안 나오면 → **TCP/UDP 전환** 버튼 또는 다른 프리셋 시도

---

## 🆘 문제 해결

| 증상 | 조치 |
|---|---|
| `401 Unauthorized` | 사용자/비밀번호 확인 |
| `404 Not Found` | 경로 프리셋 다른 항목 시도 |
| `CONNECTION_FAILED` | 카메라 IP, 같은 Wi-Fi 여부 확인 |
| 검은 화면 + 음성만 | 카메라 설정에서 H.264로 변경 (H.265 미지원) |
| 자동 업데이트 안 됨 | 인터넷 연결 + "알 수 없는 앱 설치 허용" 확인 |

---

## 📜 라이선스

본 앱은 개인/연구 목적으로 배포됩니다. 멧돼지 등 야생동물 포획은
**관할 지자체/환경청의 사전 허가**가 필요하며, 사용자 책임 하에 운용해주세요.
