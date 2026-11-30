<p align="right">🇰🇷 <b>한국어</b> | <a href="README_EN.md">🇺🇸 English</a></p>

![Remote Input Overlay](assets/banner.jpg)

# Remote Input Overlay

Android 폰에서 Parsec이나 Moonlight 같은 원격 화면 위에 투명 터치 패드를 띄워 Windows PC로 **키보드·마우스·게임패드 입력**을 보내는 무료 앱입니다.  
집에서 PC 근처라면 프로그램 설치 없이 **블루투스로 30초 만에 연결**할 수 있습니다. 밖에서 5G·LTE로 원격 조작하거나 한글 퀵채팅이 필요할 때는 **Tailscale 모드**를 쓰고, Wi-Fi 없이 충전하면서 초저지연으로 쓰고 싶을 때는 **USB 유선 모드**를 고르면 됩니다.

---

## 🎬 실제 동작 미리보기

[![실제 동작 미리보기 (클릭 시 전체 4분 28초 MP4 영상 보기)](assets/demo_preview.gif)](https://github.com/rech4210/remote-input-overlay/releases/download/v1.4.3/demo.mp4)

> [▶ 전체 고화질 시연 영상 보기 (4분 28초 · MP4)](https://github.com/rech4210/remote-input-overlay/releases/download/v1.4.3/demo.mp4)

---

## ⚡ 3가지 연결 모드 선택

| 모드 | 추천 환경 | PC 설치 | 특징 |
|:---:|:---|:---:|:---|
| **🔵 블루투스 모드** *(입문 추천)* | 집 · PC 근처 (Android 9+) | **없음 (0개)** | 폰이 실제 **블루투스 키보드·마우스·게임패드**로 동작 · 방화벽/관리자 권한 불필요 |
| **🌐 Tailscale 모드** | 외부 5G/LTE · 원거리 | `RemoteInputServer.exe` | **한/영 무관 한글 퀵채팅** · 트레이 QR 1초 연결 · WireGuard 암호화 |
| **🔌 USB 유선 모드** | PC 옆 유선 · 와이파이 불가 | `RemoteInputServer.exe` | **Wi-Fi·VPN 없이 1ms 미만 초저지연** · 충전 동시 가능 · PC 서버 기능 100% 지원 |

<table>
  <tr>
    <td align="center" width="180">
      <img src="assets/qr_apk_download.png" width="145" alt="Android APK 다운로드 QR 코드" /><br/>
      <b>📱 폰 카메라로 APK 받기</b>
    </td>
    <td>
      <b>원클릭 빠른 다운로드</b><br/><br/>
      <a href="https://github.com/rech4210/remote-input-overlay/releases/latest/download/RemoteInputOverlay-latest.apk"><img src="https://img.shields.io/badge/Android_폰용-APK_바로_받기-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 폰용 APK 다운로드" /></a><br/>
      <a href="https://github.com/rech4210/remote-input-overlay/releases/latest/download/RemoteInputServer.exe"><img src="https://img.shields.io/badge/Windows_PC용_(Tailscale_·_USB)-RemoteInputServer.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows PC용 EXE 다운로드" /></a><br/>
      <a href="https://github.com/rech4210/remote-input-overlay/releases/latest"><img src="https://img.shields.io/badge/전체_버전_&_ZIP-Releases-24292F?style=for-the-badge&logo=github&logoColor=white" alt="전체 릴리즈 보기" /></a>
    </td>
  </tr>
</table>

---

## 🔵 방법 A · 블루투스 무설치 모드 (30초 컷)

> [!TIP]
> PC에 아무것도 깔고 싶지 않거나 백신·방화벽 경고가 번거롭다면 블루투스 모드가 제일 편합니다. *(Android 9 이상)*

1. 스마트폰에 **APK 설치** → **`🔵 블루투스 (무설치)`** 선택 → **`오버레이 권한 허용`**
2. **`📡 페어링 준비`** 버튼 탭 → 허용
3. Windows **`설정 → Bluetooth 및 장치 → 장치 추가`**에서 내 폰을 추가하면 끝납니다. *(기존에 페어링돼 있었다면 한 번 제거 후 다시 페어링)*
4. 앱으로 돌아와 **`🔄 목록 새로고침`** → 페어링된 PC(`💻`) 선택 → 상단 **`오버레이 시작`** (`BT●` 초록불 확인!)

---

## 🌐 방법 B · Tailscale / 🔌 USB 유선 모드 (트레이 아이콘 + QR 팝업)

Tailscale이나 USB 유선 모드를 쓸 때만 PC에 **`RemoteInputServer.exe`**를 실행하세요.  
`v1.5.0`부터는 까만 콘솔 창 대신 **작업표시줄 트레이 아이콘**으로 조용히 켜집니다. 트레이 아이콘을 누르면 폰 카메라로 바로 찍을 수 있는 **QR 코드 창**이 뜨고 **부팅 자동 실행**이나 **USB 연결(`adb reverse`)**도 메뉴에서 한 번에 켤 수 있습니다.

```mermaid
flowchart LR
    A["1. PC 서버 실행<br/>(트레이 아이콘으로 자동 실행)"] --> B["2. 트레이 클릭 → QR 창 열기<br/>(USB는 메뉴에서 USB 연결 클릭)"]
    B --> C["3. 앱에서 QR 스캔<br/>(IP·토큰 자동 입력)"]
    C --> D["4. 상단 [오버레이 시작]<br/>(TS● / USB● 초록불 확인)"]
```

<details>
<summary><b>Tailscale · USB 모드 상세 체크리스트 (클릭해서 펼치기)</b></summary>

| 기기 | 설치할 프로그램 | 다운로드 |
|:---:|:---|:---|
| **PC** *(Win 10/11 64비트)* | **RemoteInputServer.exe** *(트레이 앱)* | [EXE 바로 받기](https://github.com/rech4210/remote-input-overlay/releases/latest/download/RemoteInputServer.exe) |
| **PC** *(외부 원격 시)* | **Tailscale** | [PC용 Tailscale 설치](https://tailscale.com/download/windows) |
| **스마트폰** *(외부 원격 시)* | **Tailscale** | [Google Play 스토어](https://play.google.com/store/apps/details?id=com.tailscale.ipn) |

- [ ] **Tailscale 모드**: PC·폰 모두 Tailscale 같은 계정 로그인 후 ON → 트레이 아이콘 → **`📷 QR 코드 보기`** → 앱에서 스캔 → **`오버레이 시작`**
- [ ] **USB 유선 모드**: 폰 USB 디버깅 허용 후 케이블 연결 → PC 트레이 메뉴에서 **`🔌 USB 유선 연결 (adb reverse)`** 클릭 → 앱에서 **`🔌 USB 유선`**(`127.0.0.1`) 선택 → **`오버레이 시작`**

</details>

---

## 🎮 조작 및 주요 기능

| 아이콘 | 기능 |
|:---:|:---|
| **`⠿` / `🔒`** | 드래그해 위치 이동 *(가로/세로 각각 저장, 축소 알약 상태에서도 이동 가능)* |
| **`✎`** | 배치 편집 모드 바로 켜기/끄기 *(이동·이름·크기·고정·복제·이미지·타이머·2단계 키·**🔗 키 그룹 묶기**)* |
| **`⚙`** | **2탭 제어 패널** (`⚡ 빠른 제어`: 프리셋 1~5 원탭 전환·가이더·퀵채팅 / `🛠 상세 설정`: 테마·크기·조이스틱·도구) |
| **`–` / `+`** | **💊 초소형 알약 접기 / 펼치기** *(접으면 `⠿ + TS●`만 남아 시야 확보, 드래그 이동 가능)* |
| **`●`** | 연결 상태 *(초록=연결 · 노랑=재접속 · 빨강=끊김 / 탭 시 즉시 재접속)* |

<details>
<summary><b>v2.0.0 주요 기능 자세히 보기 (클릭해서 펼치기)</b></summary>

- **⚡ 원탭 빠른 시작 & 빠른 설정 타일**: 앱을 열면 맨 위에 **`오버레이 시작`** 버튼이 바로 뜨고, 권한이 이미 허용돼 있으면 권한 버튼은 숨겨집니다. 상단 알림바(`[재연결] [접기/펼치기] [종료]`)와 삼성·안드로이드 빠른 설정 패널의 **`Remote Overlay` 타일**로 게임 도중에도 바로 끄고 켤 수 있습니다.
- **🔗 키 그룹 묶기 (`✎ → ☐ 다중선택 → 🔗 묶기`)**: 여러 스킬 키를 그룹으로 묶어 자석처럼 한 번에 옮기고 가로·세로 정렬할 수 있습니다. 플레이 모드에서는 일반 키와 0% 차이 없이 똑같이 동작합니다.
- **🎮 콘솔 게임패드 & 듀얼 스틱 (`⚙ → 상세 설정 → 이동·조이스틱 / 키·패드 도구`)**: 블루투스 HID 진짜 게임패드(아날로그 듀얼 스틱 + ABXY)와 PC 키보드·마우스 호환 콘솔 패드 배치(우측 스틱 마우스 시점)를 원클릭으로 적용할 수 있습니다.
- **🕹 무간격 햅틱 D-PAD & 조이스틱**: 좌측 D-PAD에 빈틈 없는 4방향 슬라이드 판정과 방향 전환 미세 햅틱을 적용해 유리 화면에서도 멈칫함 없이 방향을 바꿀 수 있습니다.
- **📱 삼성 DeX · 포터블 모니터 전용 화면**: 풀스크린 OLED 다크 캔버스(화면 꺼짐 방지 ON)와 `한/영`, `PrtSc`, 가운데 마우스 클릭, PC 볼륨 키를 지원합니다.
- **🖱 트랙패드 2손가락 스크롤 & `✊잡기` 드래그**: 드래그=마우스 이동, 1지 탭=좌클릭, 2지 탭=우클릭, **2손가락 상하 드래그=마우스 휠 스크롤**, **`✊잡기`** 좌클릭 드래그 고정 지원.
- **🔁 2단계 교대 키 & ⏱ 60분 타이머 & 🎯 2D 스킬 가이더**: 1타/2타 교대 입력, 장기 쿨타임 10초 전 상단 초슬림 HUD 필 알림, 9×9 바닥 발판 마킹 지원.
- **🎨 6종 테마 · 개별 버튼 8색 & 사이드 도킹 Live Peek**: 좌/우 사이드 도킹(`⇄`)과 슬라이더 조절 중 자동 반투명화 지원.
- **💬 한/영 퀵 채팅 & ☁️ 추천 프리셋 갤러리**: Windows 한/영 상태와 무관하게 한글·영문 즉시 전송, 슬롯 1~5 원탭 전환.

</details>

<details>
<summary><b>자주 묻는 질문 / 문제 해결 (클릭해서 펼치기)</b></summary>

- **블루투스 페어링했는데 연결(`BT●`)이 안 돼요**: Windows는 최초 페어링 시점의 HID 정보만 캐시합니다. 앱에서 **`📡 페어링 준비`**를 먼저 누른 상태에서 Windows Bluetooth 설정의 기존 폰을 **장치 제거** 후 다시 추가해 주세요.
- **Windows에서 "PC 보호" 파란 창이나 접근 오류가 떠요**: 개인 배포 서명 없는 `.exe` 파일이라 최초 1회 경고가 뜰 수 있습니다. `추가 정보 → 실행` 또는 파일 우클릭 → **속성 → 차단 해제**를 체크해 주세요. 아예 EXE 없이 쓰고 싶다면 **🔵 블루투스 무설치 모드**를 추천합니다.
- **초록불인데 PC 게임에 키가 안 먹혀요**: Tailscale/USB 모드에서는 `RemoteInputServer.exe`를 **관리자 권한으로 실행**해야 관리자 권한 게임에 입력이 전달됩니다.
- **버튼 위치가 꼬였거나 초기화하고 싶어요**: `⚙ → 빠른 제어 → 📋 프리셋 → ⭐ 기본 추천 배치 불러오기`를 누르면 현재 화면 해상도에 맞춰 초기화됩니다.

</details>

---

## 💬 피드백 · 프리셋 공유

- **💬 피드백 / 버그 제보 (비로그인 가능)**: https://forms.gle/gepva2zctACe9hUK8
- **📤 추천 프리셋 공유 신청 (Google 로그인 필요)**: https://forms.gle/TFwHwKtfB8uzeE1U8

---

## ⚠️ 유의 사항 및 면책 안내

> [!WARNING]
> 본 프로그램은 개인의 원격 입력 편의를 위해 만들었고 사용에 따른 책임은 사용자 본인에게 있습니다.

- **Tailscale 계정 보안과 `.overlay_token` 파일 관리**는 직접 주의해 주세요.
- 앱 개선을 위해 버전·해상도·연결 방식·연결 성공 여부 같은 익명 통계만 수집하며 **키 입력·채팅·IP·토큰은 절대 수집하지 않습니다.** 메인 화면 하단 스위치에서 언제든 끌 수 있습니다.
- 대상 게임이나 보안 프로그램의 정책에 따라 일부 입력이 제한될 수 있고 이로 인한 불이익은 개발자가 책임지지 않습니다.
