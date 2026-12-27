# Fullteq 0.9.0 Beta

**한국어** | [English](README.en.md)

Fullteq는 macOS용 패시브 진공관 프로그램 이퀄라이저 플러그인입니다. 5단계 패시브 EQ 네트워크, 3극관 스타일 새추레이션 스테이지, 히스테리시스와 고주파 철손(iron loss)을 포함한 트랜스포머 코어를 모델링합니다.

![Fullteq 패널](docs/fullteq-ui.png)

## 다운로드

**[최신 릴리스 다운로드](https://github.com/EEF-SOWA/Fullteq/releases/latest)**

| 플랫폼 | 파일 | 포맷 |
| --- | --- | --- |
| macOS (Universal 2, macOS 15 이상) | `Fullteq-0.9.0-macOS-universal.zip` | VST3, AU, Standalone |
| Windows x64 | `Fullteq-Windows-x64.zip` | VST3, Standalone |

설치 방법은 ZIP에 들어 있는 `INSTALL.txt`를 참고하세요. macOS 빌드는 ad-hoc 서명만 되어 있고 공증되지 않아 처음 실행할 때 차단될 수 있습니다. Windows 빌드는 GitHub Actions에서 자동으로 빌드하며, DAW에서 테스트하지 않았습니다.

## 포맷 및 요구 사항

- macOS 11 이상(소스 빌드 기준), Universal 2 (`arm64` 및 `x86_64`)
- VST3, AU, Standalone
- 44.1, 48, 88.2, 96, 176.4, 192 kHz 호스트

## 설치

1. GitHub Releases에서 `Fullteq-0.9.0-macOS-universal.zip`을 다운로드합니다.
2. `SHA256SUMS.txt`로 다운로드 파일의 무결성을 검증합니다.
3. `Install Fullteq.command`를 실행합니다.

설치 스크립트는 플러그인을 현재 사용자의 Audio Plug-Ins 폴더에, Standalone 앱을 `~/Applications`에 복사합니다. `sudo`는 사용하지 않습니다.

이 베타 버전은 ad-hoc 서명만 적용되어 있으며 공증(notarization)되어 있지 않습니다. macOS Gatekeeper가 Standalone 앱 실행을 차단할 수 있으며, 이 경우 앱을 우클릭하여 열기(Open)를 선택합니다. 호스트가 플러그인 로드를 거부하는 경우 `INSTALL.txt`를 참고하여 설치된 번들의 격리(quarantine) 속성을 제거하시기 바랍니다. 해당 명령은 지정된 번들에 대해서만 macOS 보호 수준을 완화합니다.

## 컨트롤

| 컨트롤 | 기능 |
| --- | --- |
| CPS | 저역 주파수 다이얼: 20, 30, 60, 100 Hz |
| LOW BOOST | 700 Hz 고정 코너를 갖는 광대역 로우 셸프 |
| LOW ATTEN | CPS에 따라 코너 주파수가 변하는 로우 컷 셸프 |
| KCS | 고역 주파수 다이얼: 3 ~ 16 kHz |
| HIGH BOOST | BANDWIDTH 컨트롤이 적용되는 공진형 하이 피크 |
| BANDWIDTH | SHARP (0) ~ BROAD (10) |
| ATTEN SEL | 5, 10, 20 kHz 하이 컷 셸프 주파수 선택 |
| HIGH ATTEN | ATTEN SEL 주파수에서의 하이 셸프 컷 |
| INPUT / OUTPUT | 입력 및 출력 트림 |
| DRIVE | 진공관 및 트랜스포머 새추레이션 |
| IN | 패시브 EQ 네트워크만 온/오프 전환 |
| TUBE / XFMR | 진공관 및 트랜스포머 스테이지 온/오프 전환 |
| POWER | 전체 프로세서 바이패스 |

`IN`을 끄면 패시브 EQ만 바이패스되어 진공관과 트랜스포머를 컬러 스테이지로 활용할 수 있습니다. `POWER`를 끄면 레이턴시가 정렬된 드라이 경로와 비교할 수 있습니다.

## 빌드 및 테스트

```sh
cmake -B build -DCMAKE_BUILD_TYPE=Release -DFULLTEQ_INSTALL_PLUGINS=OFF
cmake --build build --target FullteqTests --parallel 4
./build/FullteqTests_artefacts/Release/FullteqTests
cmake --build build --target Fullteq_VST3 Fullteq_AU Fullteq_Standalone --parallel 4
```

빌드와 동시에 설치하려면 `-DFULLTEQ_INSTALL_PLUGINS=OFF` 옵션을 생략합니다.

## 검증

이 베타 버전은 오프라인 DSP 테스트 스위트, VST3 대상 `pluginval` strictness 10, AU 대상 `auval` 검증을 통과합니다. 테스트된 호스트는 Ableton Live 12.4.6뿐입니다. 자세한 검증 결과는 GitHub 릴리스 페이지를 참고하시기 바랍니다. 다운로드한 파일은 `SHA256SUMS.txt`로 검증하시기 바랍니다.

## 라이선스

Fullteq는 GNU Affero General Public License v3.0 하에 배포되는 자유 소프트웨어입니다. 자세한 내용은 `LICENSE`를 참고하시기 바랍니다. 전체 소스 코드는 <https://github.com/EEF-SOWA/Fullteq>에서 확인할 수 있습니다.

JUCE 8.0.6은 AGPLv3 하에 사용되며, 내장된 Jost 서체는 SIL Open Font License 1.1 하에 사용됩니다. `THIRD_PARTY_NOTICES.md`와 `Source/Fonts/OFL.txt`를 참고하시기 바랍니다.

## 알려진 제한 사항

- 이 베타 버전은 Apple Developer ID로 서명되지 않았으며 공증되어 있지 않습니다.
- 명시된 최소 지원 버전은 macOS 11이지만, 현재 테스트는 더 최신 macOS에서 진행되었습니다.
- 테스트된 호스트는 Ableton Live뿐입니다.
- Windows 빌드는 호스트에서 테스트하지 않았습니다.
- AAX와 복사 방지(copy protection) 기능은 포함되어 있지 않습니다.
