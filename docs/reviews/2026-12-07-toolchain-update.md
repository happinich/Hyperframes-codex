# 주간 제작 환경 업데이트 · 2026-12-07

자동화 `hyperframes` · 시작 09:02:05 KST · `main`, 시작 HEAD `2cef97e`.
AGENTS·성공 규칙·작업 흐름·[직전 검증 기록](2026-11-30-toolchain-update.md)을 읽고
렌더·TTS·설치 충돌이 없음을 확인했다. 변경 전 Git 상태 2,707항목과 설정·잠금·설치 정보는
`tmp/maintenance/2026-12-07/backups/`에 보관했다.

## 적용 버전

| 항목 | 이전 | 적용 |
| --- | --- | --- |
| Hyperframes | 0.9.107 | 0.10.17 |
| uv | 0.13.10 | 0.13.13 |
| Node.js Homebrew 패키지 | 22.23.5_2 | 22.23.5_3 |
| filelock | 4.3.2 | 4.3.3 |
| httpcore2 / httpx2 | 2.16.2 | 2.18.0 |
| huggingface-hub | 2.5.0 | 2.6.0 |
| idna | 3.20 | 3.21 |
| regex | 2026.11.25 | 2026.12.6 |

Node 실행 버전은 **22.23.5**로 같으며 메이저 변경은 없다. Homebrew·프로젝트 Python
3.14.10, FFmpeg/ffprobe 9.1, npm 10.9.9, canvas 3.2.3, MLX·mlx-metal 0.32.5,
mlx-whisper 0.4.3, python-dotenv 1.2.4, pytest 9.2.0, pip 26.3 등은 최신 안정 배포 확인
결과에 맞춰 유지했다. mpmath 1.4.1은 SymPy 1.14.0의 `<1.4` 조건 때문에 1.3.0을 유지했다.

### Hyperframes 0.10 호환성

[0.10.0 변경 기록](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.0)의 명시적인
breaking change는 Undici 8 도입과 Node **22.19 이상** 요구다. npm의 Hyperframes·Undici
engine 조건을 확인했고 기존 22.23.5가 충족했다. Node 메이저를 올리거나 engine 조건을
우회하지 않았다. 공식 GitHub API에서 이전 버전 이후 안정 릴리스 15개와
[0.10.17](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.17)을 확인했다.
웹의 `/latest` 첫 응답은 0.10.15였으나 정확한 태그 페이지·API·npm latest가 0.10.17로 일치했다.

0.10.17은 sealed preview의 메모리·로딩 처리, 잠긴 ffmpeg/ffprobe spawn 재시도,
긴 오디오 분석의 call-stack 처리 등을 수정한다. 로컬 렌더 호환성만 검증했으며
Studio의 전체 UI·장편 성능·클라우드 렌더 개선을 측정한 것은 아니다. 릴리스의 Auto 효과
배치 기능은 이번 점검에서 사용하지 않았고 이야기별 편집 규칙을 바꾸지 않았다.

| npm 잠금 항목 | 이전 | 적용 |
| --- | --- | --- |
| `hyperframes` | 0.9.107 | 0.10.17 |
| `undici` | 7.30.1 | 8.13.0 |
| 최상위 `@puppeteer/browsers` | 3.3.0 | 3.3.1 |
| `puppeteer-core` 내부 `@puppeteer/browsers` | 없음 | 3.3.0 |

공식 npm 레지스트리와 패키지 요구 범위 내에서 갱신했고 강제 override는 없다.
격리 후보 잠금으로 `npm ci`를 재실행해 설치를 재현했다. 기준·격리·재설치·최종 audit는
모두 0건이며 engine 경고는 없었다.

### Homebrew와 Node 지원

공식 formula와 dry-run을 확인하고 Node 재빌드·uv 두 항목 및 필요한 의존성만 갱신했다.
의존성은 ca-certificates 2026-11-05→2026-12-03, simdjson 5.3.0→5.4.1,
xz 5.8.4→5.8.5, zstd 1.5.7_1→1.6.0이다. 자동 cleanup과 설치된 다른 종속 패키지의
추가 갱신을 끄고 이전 여섯 keg가 남아 있음을 확인했다. 외부 tap 신뢰 설정은 바꾸지 않았다.
Node·Python·FFmpeg·uv linkage 검사 통과 후 Homebrew 개발자 모드를 원래의 disabled로 복구했다.

[Node 공식 지원표](https://nodejs.org/en/about/previous-releases)와
[공식 일정](https://github.com/nodejs/Release/blob/main/schedule.json)의 LTS 22·24·26을
대조했다. Node 22의 공식 지원 종료는 2027-04-30이며 Homebrew deprecated 표시는 기존과 같다.
[uv 0.13.13](https://github.com/astral-sh/uv/releases/tag/0.13.13) 및 사이의 0.13.11·0.13.12
안정 릴리스 기록을 확인했다. 대상 플랫폼·인덱스 오류 안내와 잠금 관련 수정 등이 포함된다.
preview 기능을 켜지 않았고 프로젝트 Python 3.14.10 선택을 유지했다.

### Python 변경 내용

공식 PyPI의 안정·non-yanked 파일과 Python 요구 조건을 확인해 격리 설치했다.
Python 상·하한과 활성 의존 범위를 43개 패키지에 대해 별도로 대조했다.

- [filelock 4.3.3](https://github.com/tox-dev/filelock/releases/tag/4.3.3)은 async lock 해제와 POSIX marker 정리 등을 수정한다. Unix lock 경로의 symlink를 따라 대상 존재 여부를 드러내던 동작도 보완한다. 별도의 CVE나 이 프로젝트의 악용 가능성을 추정하지 않았다.
- [HTTPX2 변경 기록](https://github.com/pydantic/httpx2/blob/main/src/httpx2/CHANGELOG.md)은 다른 origin으로 redirect할 때 Proxy-Authorization 제거, 줄 단위 응답의 기본 크기 제한, WebSocket 조각 병합 등을 안내한다. [HTTPCore2 변경 기록](https://github.com/pydantic/httpx2/blob/main/src/httpcore2/CHANGELOG.md)은 HTTP/2 기본 동시성, 연결 재사용과 Linux TLS 기본 설정 등을 보완한다. 기존 사용 경로와 실제 HTTPS GET을 검증했으며 프록시·대용량 스트리밍 전체를 시험한 것은 아니다.
- [huggingface-hub 2.6.0](https://github.com/huggingface/huggingface_hub/releases/tag/v2.6.0)은 resource group과 billing CLI/API 등의 기능을 추가한다. 새 원격 작업·결제·자원 변경을 실행하지 않고 캐시된 모델의 오프라인 음성 정렬로 기존 경로를 검증했다.
- [idna 3.21](https://pypi.org/project/idna/3.21/)은 최소 Python을 3.10으로 높이고 긴 입력의 codec 처리 등을 보완한다. 공식 소스 배포의 SHA-256을 확인한 뒤 포함된 HISTORY.md를 읽었다. 프로젝트 3.14.10과 의존 조건을 충족한다.
- [regex 2026.12.6](https://pypi.org/project/regex/2026.12.6/)은 이전·현재 공식 소스 배포의 SHA-256을 대조했다. 부정 문자 집합, 비 ASCII 공백, branch reset group, fuzzy section 호출 등의 수정이 포함된다. [측정 요약](2026-12-07-toolchain-update.json)에 변경 파일 목록을 기록했다.

## ElevenLabs V4

인증된 읽기 전용 `GET /v1/models`에서 `eleven_v4`의 HTTP 200·TTS 지원과
요청/구독자 상한 100,000자를 확인했다. [공식 보이스 설정 문서](https://github.com/elevenlabs/skills/blob/main/text-to-speech/references/voice-settings.md)는
지난주와 바이트 단위로 같았다. 문서 SHA-256은 측정 요약에 보관했다.

모델·요청·제작 지침을 바꿀 새 근거가 없어 설정을 유지한다. Stability 0.5 /
Similarity 0.75만 전송하고 Style·Speed·Speaker Boost·SSML·미구현 clone_strength는
추가하지 않는다. 실제 제작 청크 1,000~1,300자·순차 생성·문맥 연결과 본편 1.00배속도
유지했다. 제작 스킬에 수정할 고정 런타임 버전이나 요청 규칙이 없어 스킬은 변경하지 않았다.
유료 합성은 실행하지 않았으므로 새 TTS 음질을 검증한 결과가 아니다.

## 검증 결과

| 검사 | 결과 |
| --- | --- |
| 격리·최종 테스트 | 각각 69 passed |
| Python 호환성 | 43개 메타데이터 대조, pip·uv 검사 통과 |
| MLX GPU / NumPy·Numba·Torch | 연산·import 통과 |
| Pillow / TLS | RGB·RGBA PNG 왕복 및 HTTPS GET 200 |
| 기존 10초 Whisper 정렬 | 격리·최종 각각 100%, 요구 기준 92% |
| npm audit | 기준·격리·잠금 재설치·최종 각각 0건 |
| 제작 CLI | 가로·세로 `--strict`, 세로 `--composition` 경로 통과 |
| lint | 오류 0, 로컬 글꼴 이식성 경고 1 |
| 가로 / 세로 / canvas 자막 | 1920×1080 / 1080×1920 / 1920×1080, 각각 60fps·180프레임·H.264/AAC |
| 영상·음성 길이 | 각각 3.000초, 불일치 없음 |
| 1초 이상 freeze / black | 없음 |

격리 단일 worker와 최종 기본 worker 렌더를 각각 확인했다. 가로·세로의
0·1.5·2.95초, canvas의 0.8·1.5·2.7초 실제 프레임 아홉 장을 개별 확인했다.
한글 잘림·겹침 없이 원과 진행 막대가 움직이고 “둘.”, “우리는 분명 셋이었어요.”가
기존 타이밍에 나타났다. 1.5초 자막 공백은 입력상 정상이다. Apple 로컬 글꼴 경고는
현재 Mac의 출력에서 정상임을 확인했으며 다른 기기·클라우드의 글꼴 호환성을 뜻하지 않는다.

## 보존·복구·재현

초기 Homebrew 설치 목록 수집이 Homebrew 자체 업데이트와 겹쳐 Ruby 로딩 오류로 실패했다.
업데이트 종료 뒤 목록을 재수집해 성공했으며 패키지 변경 전 상태를 보관했다.
초기 IDNA의 구 HISTORY.rst 주소는 404여서 공식 PyPI 소스 배포의 HISTORY.md로 확인했다.
두 조회 오류는 해결됐고 운영 설치·테스트·렌더 실패나 복구할 변경은 없었다.

변경 전 `.venv`·`node_modules` 전체와 설정·잠금·버전·Homebrew 링크 정보를 보관했다.
기존 실험 음성과 미디어를 복사해 이번 진단 폴더에만 출력했다. 기존 Git 2,707항목,
완료 프로젝트·승인 원고·원본 음성·생성 미디어·별도 Remotion 저장소를 보존했다.
유료 TTS·이미지·음악 생성과 업로드는 모두 0회다.

npm·Python 잠금과 실행 문서, 이 기록과 측정 요약의 일곱 파일만 커밋·푸시한다.
직접 Python 요구 파일은 변경할 버전이 없어 유지했다. 재현 명령은 다음과 같다.

```bash
uv venv --python 3.14.10 .venv
uv pip sync --strict --python .venv/bin/python --link-mode copy requirements.lock
npm ci
npm audit
.venv/bin/python -m pytest -q
```

이 검증의 범위는 로컬 짧은 렌더와 기존 음성 정렬이다. 완성 작품 전체 시청·청취,
새 유료 합성·장편 성능·Studio 전체 UI·클라우드 렌더 검증을 대신하지 않는다.
