# 안녕하세요, teabacksan입니다 👋

오픈소스 소프트웨어를 직접 쓰다가 불편한 점을 찾아 고치고, 그 개선을 원작 프로젝트에 기여하고 있습니다.

## 🎬 FilmCraft 기여

[FilmCraft](https://github.com/storytold/filmcraft)는 Rust로 처음부터 만든 오픈소스 비선형 동영상 편집기입니다.
**음성 받아쓰기(Transcript)** 기능을 실제로 쓰면서 부딪힌 문제를 고쳐서 원작에 풀 리퀘스트(PR)로 보냈습니다.

| PR | 내용 | 규모 |
|---|---|---|
| [#5371](https://github.com/storytold/filmcraft/pull/5371) | 대본 탭에서 전체 선택·복사 | +184 / −1 |
| [#5372](https://github.com/storytold/filmcraft/pull/5372) | 대본을 대본 파일로 내보내기 (`.txt`, `.docx`, `.hwpx`) | +1,115 / −2 |
| [#5373](https://github.com/storytold/filmcraft/pull/5373) | 23분이 넘는 긴 녹음(강의·인터뷰)도 받아쓰기 | +444 / −35 |
| [#5502](https://github.com/storytold/filmcraft/pull/5502) | 긴 녹음을 10분 단위로 나눠 받아쓰고, 멈춘 곳부터 이어서 하기 | +1,165 / −49 |

👉 **내가 낸 PR 전체 보기:** [storytold/filmcraft — PRs by teabacksan](https://github.com/storytold/filmcraft/pulls?q=author%3Ateabacksan)

### 왜 고쳤나
- 1시간 42분짜리 한국어 강의를 받아쓰려 했는데, FilmCraft가 "오디오가 없다"는 메시지를 띄우며 멈췄습니다. 원인을 찾아보니 약 23분이 넘는 녹음은 메모리 한계 때문에 처리하지 못하는 문제였습니다.
- 받아쓴 결과를 복사하거나 문서로 꺼낼 방법이 없었습니다. 그래서 한국에서 많이 쓰는 **한글(.hwpx)** 형식까지 내보낼 수 있게 했습니다.

---

<sub>English: I contribute fixes to open-source tools I use. Currently improving speech-to-text transcripts in the FilmCraft video editor: long-recording support, resumable transcription, and transcript export (.txt / .docx / .hwpx).</sub>
