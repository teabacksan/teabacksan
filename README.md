# 안녕하세요, teabacksan입니다 👋

오픈소스 소프트웨어를 직접 쓰다가 불편한 점을 찾아 고치고, 그 개선을 원작 프로젝트에 기여하고 있습니다.

## 🎬 FilmCraft 기여

[FilmCraft](https://github.com/storytold/filmcraft)는 Rust로 처음부터 만든 오픈소스 비선형 동영상 편집기입니다.
**음성 받아쓰기(Transcript)** 기능을 실제로 쓰면서 부딪힌 문제를 고쳐서 원작에 풀 리퀘스트(PR)로 보냈습니다.

| PR | 내용 | 규모 |
|---|---|---|
| [#5371](https://github.com/storytold/filmcraft/pull/5371) | 대본 탭에서 전체 선택·복사 | +226 / −1 |
| [#5372](https://github.com/storytold/filmcraft/pull/5372) | 대본을 대본 파일로 내보내기 (`.txt`, `.docx`, `.hwpx`) | +1,173 / −2 |
| [#5373](https://github.com/storytold/filmcraft/pull/5373) | 23분이 넘는 긴 녹음(강의·인터뷰)도 받아쓰기 — 관리자 리뷰 완료, 막는 문제 없음 | +378 / −14 |
| [#5502](https://github.com/storytold/filmcraft/pull/5502) | 긴 녹음을 메모리에 맞는 크기(최소 10분)로 나눠 받아쓰고, 멈춘 곳부터 이어서 하기 | +1,492 / −38 |
| [#5526](https://github.com/storytold/filmcraft/pull/5526) | 시작할 때 데모 프로젝트 대신 홈 화면과 빈 프로젝트로 열기 | +108 / −21 |

## 🧩 craft-libs 기여 (Craft 앱 공용 라이브러리)

FilmCraft의 음성 받아쓰기 엔진이 여러 Craft 앱이 함께 쓰는 공용 라이브러리 `craft-asr`로 옮겨 가면서, 긴 녹음 작업 중 엔진 쪽 개선을 그곳에 따로 제안했습니다.

| PR | 내용 | 규모 |
|---|---|---|
| [craft-libs#6568](https://github.com/storytold/craft-libs/pull/6568) | 긴 녹음의 큰 버퍼가 메모리에 안 들어가도 프로그램이 죽지 않고 오류로 끝나게 하기 | +70 / −25 |

👉 **내가 낸 PR 전체 보기:** [storytold/filmcraft — PRs by teabacksan](https://github.com/storytold/filmcraft/pulls?q=author%3Ateabacksan)

### 왜 고쳤나
- 1시간 42분짜리 한국어 강의를 받아쓰려 했는데, FilmCraft가 "오디오가 없다"는 메시지를 띄우며 멈췄습니다. 원인을 찾아보니 약 23분이 넘는 녹음은 메모리 한계 때문에 처리하지 못하는 문제였습니다.
- 받아쓴 결과를 복사하거나 문서로 꺼낼 방법이 없었습니다. 그래서 한국에서 많이 쓰는 **한글(.hwpx)** 형식까지 내보낼 수 있게 했습니다.
- FilmCraft를 켤 때마다 데모 프로젝트가 열려 불편했습니다. 같은 불편을 말한 이슈가 여러 개 있어, 홈 화면과 빈 프로젝트로 시작하도록 고쳤습니다.

### 함께한 논의
- 공식 배포판에서 음성 받아쓰기(Whisper)를 켜는 논의([#2507](https://github.com/storytold/filmcraft/pull/2507))에 긴 강의를 받아쓰는 실제 사용 사례를 보탰습니다. 2026년 12월, 관리자가 조건부로 공식판 활성화를 승인했습니다.
- 화자 구분이 비슷한 목소리를 합치거나 한 사람을 여럿으로 나누는 문제를 이슈로 남겼습니다([#5592](https://github.com/storytold/filmcraft/issues/5592)). 전문 분야라 무리하게 손대지 않고, 이 분야를 아는 분이 이어받을 수 있게 정리했습니다.

---

<sub>English: I contribute fixes to open-source tools I use. Currently improving speech-to-text transcripts in the FilmCraft video editor: long-recording support, resumable transcription, transcript export (.txt / .docx / .hwpx), and starting on Home instead of the demo project. Speech-engine improvements now go to the shared `craft-asr` library in craft-libs.</sub>
