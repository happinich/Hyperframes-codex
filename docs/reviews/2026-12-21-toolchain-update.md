# 2026-12-21 제작 환경 주간 점검

Hyperframes 0.10.58, uv 0.14.0, MLX·mlx-metal 0.33.0과 호환되는 패키지를 적용했다. npm의 Hono·Node 어댑터·ws와 Python의 urllib3·PyYAML 보안 수정이 포함됐다. [검증 수치와 잠금 파일 변경 기록](2026-12-21-toolchain-update.json)

## 적용 버전

| 도구 | 기존 | 설치 |
| --- | --- | --- |
| Hyperframes | 0.10.42 | 0.10.58 |
| uv | 0.13.15 | 0.14.0 |
| MLX / mlx-metal | 0.32.5 | 0.33.0 |
| huggingface-hub | 2.7.0 | 2.8.0 |
| torch | 2.15.0 | 2.16.0 |
| filelock | 4.5.3 | 4.7.0 |
| urllib3 | 2.8.0 | 2.8.1 |
| tqdm | 4.70.1 | 4.70.2 |
| PyYAML | 6.0.4 | 6.0.5 |
| regex | 2026.12.10 | 2026.12.19 |

현재 설치 버전은 Node 22.24.0, npm 10.9.9, Homebrew·venv Python 3.14.11, FFmpeg·ffprobe 9.1(Homebrew 9.1_1), canvas 3.2.5, mlx-whisper 0.4.3, python-dotenv 1.2.4, pytest 9.2.0, pip 26.3.1이다. Homebrew 계획과 공식 레지스트리에서 이 버전들을 대조했다. Node 22 공식 지원은 2027-04-30까지다. mpmath 1.4.1 후보는 SymPy 1.14.0의 `<1.4` 요구 범위 때문에 설치판 1.3.0을 사용했다. [Node 지원 일정](https://github.com/nodejs/Release/blob/main/schedule.json) · [Homebrew formula API](https://formulae.brew.sh/formula/)

## 릴리스와 호환성

- Hyperframes는 0.10.43부터 0.10.58까지 발행된 안정 릴리스 노트와 npm 배포 정보를 대조했다. 한글 글꼴 매핑, 로컬 렌더·미디어 처리, iOS 재생 수정이 포함된다. 외부 자산과 클라우드 네트워크 제한 변경을 검토하고 프로젝트 내부 자산의 로컬 렌더를 시험했다. [Hyperframes 변경 기록](https://github.com/heygen-com/hyperframes/compare/v0.10.42...v0.10.58)
- npm 잠금에서 hono 4.13.27, @hono/node-server 2.1.13, ws 8.23.4의 보안 수정 버전을 확인했다. 변경 전후 npm audit는 모두 0건이었다. 패키지 보안 수정은 공식 릴리스에서 별도로 확인했다. [Hono](https://github.com/honojs/hono/releases/tag/v4.13.27) · [Node 어댑터](https://github.com/honojs/node-server/releases/tag/v2.1.13) · [ws](https://github.com/websockets/ws/releases/tag/8.23.4)
- uv 0.14.0은 macOS 시스템 인증서를 기본으로 사용하고 캐시 저장 방식과 다운로드·ZIP 검증을 변경한다. 공식 Apple Silicon 바이너리의 SHA256을 대조하고 새 격리 캐시로 PyPI에서 43개 패키지 설치를 재현했다. Homebrew는 uv 한 항목을 업그레이드했다. [uv 릴리스](https://github.com/astral-sh/uv/releases/tag/0.14.0)
- MLX 0.33.0은 macOS 14와 Python 3.10의 사전 빌드 배포를 종료했다. 현재 macOS 26.5.1·Python 3.14.11에서 MLX와 Metal을 함께 설치하고 GPU 연산과 로컬 Whisper 정렬을 확인했다. [MLX 릴리스](https://github.com/ml-explore/mlx/releases/tag/v0.33.0)
- Torch 2.16.0에서 제거된 TorchScript API의 직접 사용 여부를 제작 스크립트와 테스트에서 확인했다. GPU·라이브러리 점검에는 Torch import, Numba 연산, Pillow PNG 왕복, HTTPS 요청을 포함했다. Hub의 파일 전송 변경은 릴리스에서 확인했고 이번 제작 검증에는 로컬 모델 캐시를 사용했다. [PyTorch](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) · [Hugging Face Hub](https://github.com/huggingface/huggingface_hub/releases/tag/v2.8.0)
- urllib3의 HTTP 처리 보안 수정과 PyYAML의 CVE-2026-142207 수정이 포함됐다. filelock의 잠금 동작과 tqdm의 환경 설정 처리를 검토했다. regex 두 버전의 공식 소스 배포본은 SHA256을 대조했고 변경 기록에서 컴파일·시간 제한 관련 수정을 확인했다. [urllib3](https://github.com/urllib3/urllib3/releases/tag/2.8.1) · [PyYAML](https://github.com/yaml/pyyaml/releases/tag/6.0.5) · [filelock](https://github.com/tox-dev/filelock/releases/tag/4.7.0) · [tqdm](https://github.com/tqdm/tqdm/releases/tag/v4.70.2) · [regex](https://pypi.org/project/regex/2026.12.19/)

## 검증 결과

| 검사 | 결과 |
| --- | --- |
| Python 격리 후보 및 본환경 | 각 43개 패키지의 Python·활성 의존 범위 확인, 각 프로젝트 테스트 69개 통과 |
| Python 환경 재현 | 격리 uv 0.14.0 재설치, 본환경 pip·uv 검사 통과 |
| Whisper 정렬 | 기존 약 10초 음성, 후보·본환경 모두 100% |
| npm | 격리 설치·npm ci 및 본환경 audit 통과, 취약점 보고 0건 |
| Homebrew | Node·Python·FFmpeg·uv linkage 통과, developer mode를 기존 상태로 복원 |
| Hyperframes lint | 오류 0개, 로컬 글꼴 경고 1개 |
| 가로·세로 시험 렌더 | 1920×1080 및 1080×1920, 각각 60fps·180프레임·3초 |
| canvas 자막 시험 | 1920×1080, 60fps·180프레임·3초 |
| ffprobe·프레임 검사 | 세 영상 H.264/AAC, 영상·음성 길이 차 0.1초 미만, 1초 이상 정지·검은 화면 미검출 |

가로·세로 영상의 시작·중간·끝과 canvas 영상의 0.8초·1.5초·2.7초 프레임을 각각 열었다. 제목과 부제 경계, 원과 진행선의 이동, 두 자막 구문과 중간 자막 공백을 확인했다. 렌더 검증 범위는 로컬 글꼴을 쓰는 3초 샘플이다.

초기 격리 검사에서 작업 폴더 전체 탐색으로 75개가 실행됐다. 본환경의 전체 탐색은 임시 캐시 구성 후 길어져 종료했다. 이번 실행의 uv 캐시를 숨김 경로에 두고 후보와 본환경 양쪽에서 저장소의 `tests/`를 지정해 각각 69개를 검증했다.

## ElevenLabs와 복구 기록

인증된 모델 조회에서 HTTP 200, `eleven_v4`의 TTS 가용성 및 요청 상한 100,000자를 확인했다. 공식 설정 문서 SHA256은 12월 14일 기록과 일치했다. 적용 규칙은 Stability 0.5, Similarity 0.75, 본편 1.00배속과 1,000–1,300자 순차 분할이다. 이번 점검은 기존 음성을 사용했으며 유료 생성 및 미디어 업로드 건수는 각각 0건이다. [ElevenLabs 공식 설정 문서](https://github.com/elevenlabs/skills/blob/main/text-to-speech/references/voice-settings.md)

점검 시작 시각은 2026-12-21 08:59:49 KST이며, 브랜치 `main`의 시작 HEAD는 `1d1f487`이다. 제작·설치 충돌 검사를 통과한 뒤 적용했다. 변경 전 Git 상태 2,707개 항목, 설정과 잠금 파일, 기존 venv와 node_modules는 로컬 `tmp/maintenance/2026-12-21/backups/`에 보관했다. 이전 uv 0.13.15 keg도 Cellar에 남겼다. 완료 프로젝트와 별도 Remotion 저장소는 보존했다.
