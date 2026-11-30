# 주간 제작 환경 업데이트 · 2026-11-30

자동화 `hyperframes` · 시작 08:59:14 KST · `main`, 시작 HEAD `3e90676`.
AGENTS·성공 규칙·작업 흐름·[직전 검증 기록](2026-11-23-toolchain-update.md)을 읽고,
렌더·TTS·설치 충돌이 없음을 확인했다. 기존 Git 상태 2,707항목과 설정·잠금·설치 정보는
`tmp/maintenance/2026-11-30/backups/`에 보관했다.

## 적용 버전

| 항목 | 이전 | 적용 |
| --- | --- | --- |
| Hyperframes | 0.9.83 | 0.9.107 |
| FFmpeg / ffprobe | 9.0.2 (`9.0.2_1`) | 9.1 |
| uv | 0.13.9 | 0.13.10 |
| Node.js Homebrew 패키지 | 22.23.5_1 | 22.23.5_2 |
| MLX / mlx-metal | 0.32.4 | 0.32.5 |
| charset-normalizer | 3.5.2 | 3.5.3 |
| filelock | 4.3.0 | 4.3.2 |
| huggingface-hub | 2.4.0 | 2.5.0 |
| packaging | 26.3 | 26.4 |
| regex | 2026.11.19 | 2026.11.25 |

Node 실행 버전은 22.23.5로 동일하며 메이저 변경은 없다. Homebrew Python과 프로젝트
Python 3.14.10, npm 10.9.9, canvas 3.2.3, mlx-whisper 0.4.3,
python-dotenv 1.2.4, pytest 9.2.0, pip 26.3은 최신 안정 버전 확인 결과에 맞춰 유지했다.
mpmath 1.4.1은 SymPy 1.14.0의 `<1.4` 조건 때문에 1.3.0을 유지했다.

공식 Homebrew formula와 dry-run을 확인한 뒤 요청한 세 패키지와 필요한 의존성만
갱신했다. 의존성은 simdjson 5.2.0→5.3.0, dav1d 1.5.4→1.5.5,
sdl3 3.4.18→3.4.20, svt-av1 4.2.0→4.3.0이다. 자동 cleanup과 설치된 종속 패키지의
추가 갱신을 끄고 이전 일곱 keg가 남아 있음을 확인했다. 외부 tap의 신뢰 설정은 바꾸지 않았다.
Node·Python·FFmpeg·uv linkage 검사를 통과했고, 검사로 켜진 Homebrew 개발자 모드는 다시 껐다.

[Node 공식 지원표](https://nodejs.org/en/about/previous-releases)와
[공식 일정](https://github.com/nodejs/Release/blob/main/schedule.json)을 대조했다.
지원 중인 LTS 22·24·26 가운데 기존 22를 유지한다. Homebrew의 deprecated 표시는 기존과 같으며
공식 22 계열 지원 종료는 2027-04-30이다.

### npm 잠금 갱신

Hyperframes를 정확한 버전에 고정하고 공식 npm 레지스트리에서 허용 범위 내 의존성을 갱신했다.
잠금 파일의 변경은 Hyperframes를 포함해 38항목이며, sharp의 플랫폼별 선택 패키지도 포함한다.

| 주요 항목 | 이전 | 적용 |
| --- | --- | --- |
| `sharp` / 플랫폼 패키지 | 0.35.5 | 0.35.6 |
| sharp libvips 패키지 | 1.3.4 | 1.3.5 |
| `@puppeteer/browsers` | 3.2.7 | 3.3.0 |
| `puppeteer-core` | 25.18.1 | 25.19.0 |
| `hono` | 4.13.20 | 4.13.23 |
| `modern-tar` | 0.8.6 | 0.8.7 |
| `postcss` | 8.5.33 | 8.5.34 |
| `source-map-js` | 1.2.4 | 1.3.0 |
| `string_decoder` | 1.3.0 | 1.4.0 |
| `tar-fs` | 2.1.5 | 2.1.6 |
| `ws` | 8.23.0 | 8.23.1 |

전체 변경 항목은 [측정 요약](2026-11-30-toolchain-update.json)에 기록했다.
undici는 7.30.1을 유지하며 강제 override는 없다. 격리 후보의 잠금으로 `npm ci`를 재실행했고,
기준·격리·잠금 재설치·최종 npm audit는 모두 0건이었다.

## 공식 변경 내용과 적용 판단

- [Hyperframes 0.9.107](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.107)은 sealed preview의 clip ID, 렌더 간 프레임 캐시 보존, 많은 코어가 있는 기기의 프레임 추출 메모리 사용 등을 수정한다. 로컬 CLI·렌더 호환성을 검증했으며 장편 성능 개선을 측정한 것은 아니다.
- [uv 0.13.10](https://github.com/astral-sh/uv/releases/tag/0.13.10)은 GHSA-vjvj-3m3f-fgmm 대응과 wheel ZIP 크기 불일치 거부, 잠금 의존성 검증 등을 안내한다. 안정 릴리스를 적용했으며 preview 기능은 켜지 않았다.
- [FFmpeg 9.1 공식 발표](https://ffmpeg.org/index.html)와 [9.1 변경 기록](https://github.com/FFmpeg/FFmpeg/blob/n9.1/Changelog)은 AAC 인코더 개선과 libcurl 프로토콜 등을 안내한다. 기존 H.264/AAC 출력·필터·자막 경로를 점검했으며 새 기능을 제작 기본값에 추가하지 않았다.
- [MLX 0.32.5](https://github.com/ml-explore/mlx/releases/tag/v0.32.5)는 Metal SDPA 커널과 범위 밖 읽기 등 수정 사항을 포함한다. mlx-metal도 같은 버전에 맞춰 설치하고 실제 GPU 연산과 기존 Whisper 정렬을 통과했다.
- [filelock 4.3.2](https://github.com/tox-dev/filelock/releases/tag/4.3.2)는 blobfuse2 lock 처리와 macOS subinterpreter import 등을 수정한다. [packaging 26.4](https://github.com/pypa/packaging/blob/main/CHANGELOG.rst)는 marker·specifier 처리와 API를 보완하며 Python 3.9 지원을 종료한다. 이 프로젝트의 3.14.10과 활성 의존 조건을 충족한다.
- [huggingface-hub 2.5.0](https://github.com/huggingface/huggingface_hub/releases/tag/v2.5.0)은 토큰 폐기와 sandbox 네트워크 정책 등의 기능을 추가한다. 새로운 원격 작업을 실행하지 않고 캐시 모델의 오프라인 정렬로 기존 사용 경로를 검증했다.
- [charset-normalizer 3.5.3](https://github.com/Ousret/charset_normalizer/blob/master/CHANGELOG.md)은 다중 바이트 경계와 인코딩 감지 등을 수정한다. [regex 2026.11.25](https://pypi.org/project/regex/2026.11.25/)는 이전·현재 공식 소스 배포의 SHA-256을 확인해 변경 기록을 비교했다. capture 객체 수명, fuzzy match 오류, 부정 문자 집합 및 repeat 처리 수정이 포함된다. 별도의 CVE나 이 프로젝트에서의 악용 가능성은 추정하지 않았다.

Python 후보는 공식 PyPI의 안정·non-yanked 배포와 Python 요구 범위를 확인한 뒤
격리 환경에 설치했다. 공식 Homebrew formula·npm·PyPI·GitHub 조회 원본과 검사 로그는
날짜별 로컬 점검 폴더에 보관했다.

## ElevenLabs V4

인증된 읽기 전용 `GET /v1/models`에서 `eleven_v4`의 HTTP 200·TTS 지원을 확인했다.
요청 상한과 구독자 상한은 모두 100,000자로 지난 기록과 같았다.
[공식 보이스 설정 문서](https://github.com/elevenlabs/skills/blob/main/text-to-speech/references/voice-settings.md)도
지난주와 바이트 단위로 동일했다. SHA-256은 측정 요약에 보관했다.

설정·제작 지침을 바꿀 새로운 근거가 없어 모델과 설정 파일을 유지했다.
Stability 0.5 / Similarity 0.75만 전송하며 Style·Speed·Speaker Boost·SSML과
미구현 `clone_strength`는 추가하지 않는다. 실제 제작 청크 1,000~1,300자·순차 생성과
문맥 연결, 본편 1.00배속도 유지한다. 제작 스킬에는 이번 도구 버전의 고정값이 없어
수정할 내용이 없다. 유료 합성은 실행하지 않았으므로 새 TTS의 음질을 검증한 결과는 아니다.

## 검증 결과

| 검사 | 결과 |
| --- | --- |
| 격리·최종 테스트 | 각각 69 passed |
| Python·의존 조건 | 43개 메타데이터 상·하한과 활성 의존 조건 대조, pip·uv 검사 통과 |
| MLX GPU / NumPy·Numba·Torch | 연산·import 통과 |
| Pillow / TLS | RGB·RGBA PNG 왕복 및 HTTPS GET 200 |
| 기존 10초 Whisper 정렬 | 격리·최종 각각 100%, 요구 기준 92% |
| npm 보안 검사 | 기준·격리·재설치·최종 0건 |
| 가로·세로 제작 CLI | `--strict`, 세로 `--composition` 경로 통과 |
| lint | 오류 0, 로컬 글꼴 이식성 경고 1 |
| 가로 / 세로 / canvas 자막 출력 | 1920×1080 / 1080×1920 / 1920×1080, 각각 60fps·180프레임·H.264/AAC |
| 영상·음성 길이 | 각각 3.000초, 불일치 없음 |
| 1초 이상 freeze / black | 없음 |

격리 후보의 단일 worker 렌더와 적용 후 기본 worker 렌더를 모두 확인했다.
가로·세로의 0·1.5·2.95초, canvas의 0.8·1.5·2.7초 실제 프레임 아홉 장을 개별로 확인했다.
한글 잘림·겹침 없이 원과 진행 막대가 움직였고 “둘.”, “우리는 분명 셋이었어요.”가
기존 타이밍에 나타났다. 1.5초 자막 공백은 입력상 정상이다. 로컬 Apple 글꼴 경고는
현재 Mac의 출력에서 정상임을 확인했으며 다른 기기나 클라우드의 글꼴 호환성을 뜻하지 않는다.

## 보존과 복구

변경 전 `.venv`와 `node_modules` 전체, 설정·잠금·버전·Homebrew 링크 정보를 보관했다.
검증 실패로 복구할 변경은 없었다. 원본 음성·기존 진단 미디어를 복사해 사용하고 이번 진단만
날짜별 임시 폴더에 출력했다. 기존 Git 2,707항목·완료 작품·별도 Remotion 저장소를 보존했다.
유료 TTS·이미지·음악 생성과 업로드는 모두 0회다.

`requirements.txt`, `requirements.lock`, npm 잠금과 실행 문서에 적용 버전을 동기화했다.
이 작업의 여덟 파일만 커밋·푸시 대상으로 삼는다. 재현 명령은 다음과 같다.

```bash
uv venv --python 3.14.10 .venv
uv pip sync --strict --python .venv/bin/python --link-mode copy requirements.lock
npm ci
npm audit
.venv/bin/python -m pytest -q
```

이 검증의 범위는 로컬 짧은 렌더와 기존 음성 정렬이다. 완성 작품의 전체 시청·청취와
클라우드 렌더 검증을 대신하지 않는다.
