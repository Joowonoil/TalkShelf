<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="TalkShelf">
</p>

<h1 align="center">TalkShelf</h1>

<p align="center">
  <strong>맥 카카오톡 광고 칸에 시계·달력·메모를 — 메뉴바에서 바로</strong><br>
  맥 카카오톡은 메인 창 맨 아래에 광고용 칸(400×100)을 두고 있어요. TalkShelf는 그 칸에 광고가 실리지 않게 막고, 대신 내 시계·달력·메모·그림을 올려 둬요. Apple 실리콘과 인텔 맥 모두 지원해요.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Joowonoil/TalkShelf?label=Latest%20Release&color=5B5BD6" alt="Latest Release">
  <img src="https://img.shields.io/github/downloads/Joowonoil/TalkShelf/total?label=GitHub%20Downloads&color=green" alt="GitHub Downloads">
  <img src="https://img.shields.io/badge/Price-Free-green" alt="Free">
  <img src="https://img.shields.io/badge/Platform-macOS%2026.0+-blue" alt="Platform macOS 26.0+">
  <img src="https://img.shields.io/badge/Architecture-Apple%20Silicon%20%7C%20Intel-purple" alt="Apple Silicon and Intel">
</p>

<p align="center">
  <a href="https://github.com/Joowonoil/TalkShelf/releases/latest/download/TalkShelf.dmg">다운로드</a> · <a href="https://ramterstudio.com/talkshelf/ko/">홈페이지</a> · <a href="https://github.com/Joowonoil/TalkShelf/issues">문의</a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/Joowonoil"><img src="assets/sponsor-hamster.svg" alt="Feed the hamster: sponsor the developer on GitHub Sponsors" height="74"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b> · <a href="README.ja.md">日本語</a></p>

> TalkShelf의 공식 배포·문서·문의 저장소예요. 앱은 무료이고 소스 코드는 공개하지 않아요.
>
> TalkShelf는 카카오와 무관한 비공식 도구이며, 카카오가 만들거나 승인한 것이 아니에요.

<p align="center"><img src="assets/promo-ko.jpg" alt="TalkShelf: 광고 자리에, 내 선반을" width="880"></p>

<p align="center"><img src="assets/banners-ko.png" alt="칸 예시: 시계, 이번 달 달력, 시계와 메모, 달력과 그림 (라이트·다크)" width="860"></p>

## 올려 둘 수 있는 것

- **시계와 날짜**: 12시간제·24시간제, 초 표시 선택
- **달력**: 이번 달이나 이번 주, 오늘 표시
- **메모**: 140자까지, 길이에 맞춰 글자 크기가 맞춰져요
- **그림**: PNG, JPEG, HEIC, 움직이는 GIF·WebP
- **둘로 나누기**: 칸을 반으로 나눠 양쪽에 하나씩
- **자동 업데이트**: 새 버전이 나오면 앱 안에서 바로 업데이트 (설정 → 업데이트)
- 포인트 색 5가지, 글꼴 4가지, 시스템을 따르는 라이트·다크, 한국어·영어·일본어

바꾼 내용은 30초 안에 카카오톡에 반영돼요. 카카오톡을 다시 켤 필요가 없어요.

<p align="center"><img src="assets/panel-light.png" alt="TalkShelf 패널 (라이트)" width="380">&nbsp;&nbsp;<img src="assets/panel-dark.png" alt="TalkShelf 패널 (다크)" width="380"></p>

## 설치

1. DMG를 받아 열고 **TalkShelf**를 응용 프로그램 폴더로 끌어 넣어요. Apple의 서명과 공증을 받은 앱이에요.
2. 메뉴바에서 TalkShelf를 열고 **설정하기**를 눌러요.
   - macOS가 관리자 암호를 한 번 물어봐요. hosts 항목과 작은 백그라운드 도우미를 추가하기 위해서예요.
   - 이어서 인증서 신뢰 변경을 확인해요. 이 인증서는 내 맥에서 만들어지고, 광고 서버 주소 하나에만 쓰여요.
3. 카카오톡을 ⌘Q로 끄고 다시 열어요.

설정이 끝나면 **로그인 시 실행**이 켜져요. TalkShelf가 켜져 있는 동안 칸에 내 내용이 보여요. TalkShelf가 꺼져 있으면 칸에는 카카오톡 기본 그림이 보이고, 광고는 계속 막혀 있어요.

## 작동 방식

카카오톡은 **전혀 고치지 않아요**. TalkShelf가 내 맥에서 카카오톡의 광고 요청에 광고 대신 내 시계·달력·메모·그림으로 답해요. 광고는 내려받지 않고, 칸에는 어떤 홍보물도 보여 주지 않아요.

## 설치되는 것

- `/etc/hosts`의 표시된 항목 (백업: `/etc/hosts.talkshelf-backup`)
- 작은 백그라운드 도우미: `/Library/LaunchDaemons/com.ramster.TalkShelf.relay.plist`
- 내 맥에서 만든 인증서: 로그인 키체인의 `TalkShelf local (…)`
- 내 설정·메모·그림: `~/Library/Application Support/TalkShelf/`

**설정 → 설정 되돌리기…**로 모두 지워져요.

## 제거

**설정 → 설정 되돌리기…**에서 둘 중 하나를 골라요.

- **광고 차단은 유지**: 광고 서버 주소를 계속 막아 둬요.
- **모두 되돌리기**: TalkShelf가 추가한 hosts 항목을 지워요.

어느 쪽이든 백그라운드 도우미와 인증서는 지워져요. 그다음 응용 프로그램 폴더에서 TalkShelf를 지우면 돼요.

## 개인정보

통계 수집도 계정도 없어요. 입력하거나 고른 것은 내 맥 밖으로 나가지 않아요. 이 맥의 카카오톡과 TalkShelf 사이의 연결 말고는, 하루 한 번 ramterstudio.com에 새 버전이 있는지 확인하는 것뿐이에요. 설정 → 업데이트에서 끌 수 있어요.

## 자주 묻는 질문

**카카오톡을 고치나요?** 아니요. 내 맥에서 광고 주소 하나가 가리키는 곳만 바꿔요.

**칸 자체를 없앨 수는 없나요?** 없어요. 그 자리는 카카오톡이 잡아 두고 높이도 카카오톡이 정해요. TalkShelf는 그 자리를 대신 채워요.

**카카오톡 업데이트로 안 되면요?**
- 카카오톡이 TalkShelf의 응답을 거부하게 되면, 칸에 카카오톡 기본 그림이 보이고 광고는 여전히 막혀 있어요.
- 카카오가 광고 주소를 바꾸면, TalkShelf가 업데이트될 때까지 광고가 다시 보여요.

**써도 되나요?** TalkShelf는 내 맥에서만 도는 독립적인 무료 도구예요. 본인 판단으로 사용해 주세요.

**요구 사항:** macOS 26 이상(Apple 실리콘·인텔), 맥용 카카오톡.

## 라이선스

TalkShelf와 이 저장소의 자료는 저작권이 RamterStudio에 있어요. 자세한 내용은 [LICENSE](LICENSE)를 보세요.

카카오톡은 카카오의 상표예요. 이 프로젝트는 카카오와 관련이 없어요.

---

[RamterStudio](https://ramterstudio.com)에서 만들었어요. 스튜디오의 다른 앱: [MenuPiP](https://ramterstudio.com/menupip/ko/), [LumiMax](https://ramterstudio.com/lumimax/ko/), [Ramter's Vital](https://ramterstudio.com/codex-vitals/ko/).
