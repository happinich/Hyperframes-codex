# 2026-12-14 제작 환경 주간 점검

Hyperframes 0.10.42, canvas 3.2.5, Node 22.24.0, Python 3.14.11 및 호환되는 안정 패키지를 적용했다. 격리 후보와 최종 환경에서 테스트 각각 75개가 통과했고, 기존 음성 정렬은 양쪽 모두 100%였다. 가로·세로 60fps와 canvas 자막 시험 영상의 스트림·길이·실제 프레임 검수를 통과했다. ElevenLabs `eleven_v4`와 나레이션 설정은 유지했다.

## 범위와 보존

- 실행: `hyperframes`, 2026-12-14 09:03:26 KST 예약 점검.
- 브랜치: `main`; 시작 HEAD 및 origin/main은 `7d7ea9fe19890af233ac4cd897fb8915b8a7a758`.
- 변경 전 AGENTS, success-rules, WORKFLOW, 12월 7일 점검 기록과 설치 버전을 읽고 Git 상태를 기록했다. 렌더·음성 생성·다른 설치 충돌은 없었다.
- 기존 Git 상태 2,707개 항목을 보존했다. 완료 프로젝트, 원고, 음성, 생성 미디어, 별도 Remotion 저장소는 수정하지 않았다.
- 설정·잠금 파일·설치 목록·기존 `.venv`·`node_modules`와 Homebrew 기존 keg를 `tmp/maintenance/2026-12-14/` 및 Cellar에 보존했다. 자동 cleanup과 관련 없는 dependents 업그레이드는 비활성화했다.
- 유료 TTS·이미지·음악 생성 및 업로드는 0회. 기존 10초 음성과 3초 렌더 fixture를 사용했다.

## 적용 버전

| 대상 | 이전 | 적용 |
| --- | --- | --- |
| Hyperframes | 0.10.17 | 0.10.42 |
| canvas | 3.2.3 | 3.2.5 |
| Node / Homebrew | 22.23.5 / 22.23.5_3 | 22.24.0 |
| npm | 10.9.9 | 유지 |
| Python / 프로젝트 venv | 3.14.10 | 3.14.11 |
| FFmpeg / ffprobe | 9.1 | 9.1 (Homebrew 9.1_1 재빌드) |
| uv | 0.13.13 | 0.13.15 |
| MLX / mlx-metal | 0.32.5 | 유지 |
| mlx-whisper | 0.4.3 | 유지 |
| python-dotenv | 1.2.4 | 유지 |
| pytest | 9.2.0 | 유지 |

Python 패키지 43개의 공식 PyPI 최신 안정 버전과 Python 요구 범위를 확인했다. 변경된 8개:

| 패키지 | 이전 | 적용 |
| --- | --- | --- |
| huggingface-hub | 2.6.0 | 2.7.0 |
| hf-xet | 1.8.0 | 1.8.2 |
| httpx2 / httpcore2 | 2.18.0 | 2.18.1 |
| filelock | 4.3.3 | 4.5.3 |
| idna | 3.21 | 3.22 |
| regex | 2026.12.6 | 2026.12.10 |
| pip | 26.3 | 26.3.1 |

`mpmath` 최신 1.4.1은 SymPy 1.14.0의 `<1.4` 조건과 맞지 않아 1.3.0을 유지했다. `requirements-dev.txt`의 pip와 전체 `requirements.lock`, `.python-version`, AGENTS의 현재 Python, README·WORKFLOW를 동기화했다. 직접 런타임 요구사항 `requirements.txt`는 그대로다.

npm 잠금 파일은 직접 의존 2개와 @puppeteer/browsers, acorn, giget, hono, postcss, ws, yargs 등 간접 의존 7개를 갱신했다. 정확한 전후 버전은 [JSON 기록](2026-12-14-toolchain-update.json)에 있다. 기존 undici 8.13.0 고정은 유지됐다.

Homebrew는 요청 도구 4개 외에 sqlite 3.55.0, openssl@4 4.1.1, mpg123 1.34.1, lame 4.1, sdl3 3.4.22, sdl2-compat 2.32.76, x265 4.4를 필요한 의존성으로 적용했다. 기존 버전은 삭제하지 않았다.

## 공식 변경 내용과 호환성 판단

- [Hyperframes 릴리스](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.42): 0.10.18–0.10.42 안정 릴리스 25개를 검토했다. 렌더 정지 진단, 분할 렌더 전환, 미디어 처리, 큰 blur와 워커 처리 개선을 포함한다. 0.10.31의 `laneClipsOfHtml` 진입점 이동은 현재 프로젝트 scripts/tests/package에서 사용하지 않아 소스 변경이 필요 없었다. 성능 개선량과 Studio UI 전체 동작은 이번 시험으로 입증하지 않았다.
- [canvas 3.2.5](https://github.com/Automattic/node-canvas/releases/tag/v3.2.5)와 [GIF 디코더 보안 공지](https://github.com/Automattic/node-canvas/security/advisories/GHSA-qm5x-j6f2-x44w): 조작된 GIF로 인한 범위 밖 읽기 문제의 수정 버전을 적용했다. npm audit 0건만으로 네이티브 디코더의 안전성을 판단하지 않았다.
- [Node 22.24.0](https://nodejs.org/en/blog/release/v22.24.0): 공식 보안 릴리스. HTTP/2·TLS·crypto 등의 수정을 같은 22 계열에서 적용했다. [공식 지원 일정](https://github.com/nodejs/Release/blob/main/schedule.json)상 Node 22는 2027-04-30까지 지원되며 Homebrew deprecated 표시는 유지된다. 메이저 변경은 하지 않았다.
- [Python 3.14.11](https://www.python.org/downloads/release/python-31411/): 3.14 유지보수 릴리스. 먼저 uv 관리 Python 3.14.11의 별도 venv에서 패키지·테스트·MLX·Whisper를 확인한 뒤 Homebrew Python 및 프로젝트 venv를 교체했다. macOS 개발 도구 Python은 건드리지 않았다.
- [uv 0.13.15](https://github.com/astral-sh/uv/releases/tag/0.13.15): CPython 3.14.11 설치 지원 및 다운로드·캐시·publish 수정. preview 기능은 활성화하지 않았다.
- [Hugging Face Hub 2.7.0](https://github.com/huggingface/huggingface_hub/releases/tag/v2.7.0), [hf-xet 1.8.2](https://github.com/huggingface/xet-core/releases/tag/v1.8.2): Hub CLI·메타데이터 및 Xet 캐시·수명 처리 변경을 검토하고 기존 로컬 모델의 오프라인 정렬을 확인했다. 업로드나 Hub CLI 원격 변경은 실행하지 않았다.
- [httpx2 변경 기록](https://github.com/pydantic/httpx2/blob/main/src/httpx2/CHANGELOG.md), [httpcore2 변경 기록](https://github.com/pydantic/httpx2/blob/main/src/httpcore2/CHANGELOG.md): 2.18.1을 함께 적용했다. TLS 기본값·스트림 오류 매핑 수정이 포함된다. 실제 Homebrew OpenSSL 4.1.1에서 HTTPS GET을 통과했다.
- [filelock 변경 기록](https://py-filelock.readthedocs.io/en/latest/changelog.html): 4.4–4.5의 soft lock/lease 및 read-write lock 동작·보안 수정을 검토했다. 기존 모델 캐시를 이용한 정렬이 통과했다. 프로젝트가 새 lock API를 도입한 것은 아니다.
- [idna 3.22](https://pypi.org/project/idna/3.22/), [pip 26.3.1](https://pypi.org/project/pip/26.3.1/), [regex 2026.12.10](https://pypi.org/project/regex/2026.12.10/): 공식 sdist SHA256을 대조했다. idna Bidi·오류 처리 및 pip 설치 오류 수정을 확인했고, regex의 C 구현·Python 래퍼·테스트 변경을 확인했다. regex changelog에는 두 버전 사이 추가 내용이 없어 구체적인 수정 효과는 단정하지 않았다.
- 도구별 최신 안정 버전 및 Homebrew revision은 [공식 formula API](https://formulae.brew.sh/api/formula.json)와 npm/PyPI 레지스트리로 교차 확인했다.

## ElevenLabs V4 점검

인증된 읽기 전용 `/v1/models` 응답은 HTTP 200이며 `eleven_v4`의 TTS 사용 가능 여부와 요청 상한 100,000자를 확인했다. [공식 V4 설정 문서](https://github.com/elevenlabs/skills/blob/main/text-to-speech/references/voice-settings.md)는 이전 점검과 동일했다(SHA256 `35ec0e270a3d28bfe328de370216acd2fb1db32883faeda043d8ea3f23555457`).

Stability 0.5·Similarity 0.75, 본편 1.00x, 1,000–1,300자 문장 단위 순차 chunk, sparse audio tag 및 연결 문맥 지침을 유지했다. Style·Speed·Speaker Boost·SSML·clone_strength를 새로 요청하지 않았다. 성공 규칙 JSON은 바이트 단위로 동일하며 제작 스킬에 바꿀 설정은 없었다. API 가용성 확인은 새 음성의 품질 시험을 의미하지 않는다.

## 검증 결과

| 검사 | 결과 |
| --- | --- |
| 후보 Python: uv 관리 CPython 3.14.11 | 43개 strict 요구 범위·pip check 통과, pytest 75개 통과 |
| 최종 Python: Homebrew 3.14.11 | strict 43개, pip check·uv pip check 통과, pytest 75개 통과 |
| GPU / 라이브러리 | MLX GPU 연산, Numba, Torch, Pillow RGB/RGBA PNG 왕복 및 HTTPS 통과 |
| Whisper 정렬 | 캐시된 large-v3-turbo·기존 10초 음성, 후보·최종 모두 100% |
| npm | 격리 설치와 npm ci 재현 통과; baseline/candidate/repro/final audit 모두 0건 |
| Homebrew linkage | Node·Python·FFmpeg·uv 모두 통과; developer mode disabled 복원 |
| Hyperframes lint | 오류 0, 기존 로컬 글꼴 경고 1 (`font_face_local_only`) |
| 가로 렌더 | 1920×1080, H.264/AAC, 60fps, 180프레임, 3.000초 |
| 세로 렌더 | 1080×1920, H.264/AAC, 60fps, 180프레임, 3.000초 |
| canvas 자막 렌더 | 1920×1080, H.264/AAC, 60fps, 180프레임, 3.000초 |
| 길이 / 정지 / 검은 화면 | 세 영상 A/V 길이 차 <0.1초, 1초 이상 freeze·black 감지 없음 |

실제 프레임 9개를 개별 확인했다. 가로·세로 각각 0/1.5/2.95초에서 한글 제목·부제의 경계와 겹침, 원형 오브젝트·진행선 변화를 확인했다. canvas 0.8초의 `둘.`, 1.5초의 의도된 자막 공백, 2.7초의 `우리는 분명 셋이었어요.`가 계획대로이며 잘림·깨짐이 없었다. 로컬 글꼴 시험이므로 다른 머신·클라우드의 글꼴 재현성까지 검증한 것은 아니다.

## 회복 및 복구 상태

구 uv 0.13.13은 관리 CPython 3.14.11을 찾지 못했다. 먼저 안정 uv 0.13.15를 적용한 뒤 지정한 임시 설치 폴더에서 다운로드·격리 시험이 성공했다. 이 첫 시도는 실제 Python 환경을 변경하지 않았다. uv 설치가 만든 `~/.local/bin/python3.14` 임시 실행 링크는 이 실행의 정확한 대상 경로를 확인한 뒤 제거했다. 관리 Python은 작업 폴더 안의 격리 시험용으로만 남겼다.

Homebrew 업그레이드는 성공했으나 후속 `brew list --versions`가 기존 미신뢰 외부 cask에서 종료됐다. `brew list --formula --versions`로 범위를 좁혀 설치 목록을 정상 수집했다. 외부 tap의 신뢰 설정은 바꾸지 않았다. linkage 검사가 켠 developer mode는 원래의 disabled로 복원했다.

실패한 적용은 없고 롤백은 필요하지 않았다. 필요 시 이번 실행의 백업 설정·잠금 파일·venv·node_modules와 보존된 기존 keg/opt 링크 정보로 복구할 수 있다. 기존 venv는 Homebrew opt 경로를 참조하므로 복구할 때 Python opt와 관련 의존 라이브러리도 함께 맞춰야 한다. 관련 없는 Git 변경에 restore/reset을 적용하지 않는다.

이번 검증은 짧은 로컬 진단과 기존 음성 정렬 범위다. 완성 영상 전체 재렌더, 새 유료 TTS, 클라우드 렌더, Studio UI 전수 점검, 성능 벤치마크는 실행하지 않았다. 원본 증거와 백업은 로컬 `tmp/maintenance/2026-12-14/`에 남기며 생성 미디어·비밀정보는 커밋하지 않는다.
