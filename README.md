# 안녕하세요, teabacksan입니다 👋

오픈소스 소프트웨어를 직접 쓰다가 불편한 점을 찾아 고치고, 그 개선을 원작 프로젝트에 기여하고 있습니다.

## 🎬 FilmCraft 기여

[FilmCraft](https://github.com/storytold/filmcraft)는 Rust로 처음부터 만든 오픈소스 비선형 동영상 편집기입니다.
**음성 받아쓰기(Transcript)** 기능을 실제로 쓰면서 부딪힌 문제를 고쳐서 원작에 풀 리퀘스트(PR)로 보냈습니다.

### ✅ 원작에 들어간 것

| PR | 내용 | 규모 |
|---|---|---|
| [#5373](https://github.com/storytold/filmcraft/pull/5373) | 23분이 넘는 긴 녹음(강의·인터뷰)도 받아쓰기 | +461 / −72 |
| [#5502](https://github.com/storytold/filmcraft/pull/5502) | 긴 녹음을 메모리에 맞는 크기(최소 10분)로 나눠 받아쓰고, 멈춘 곳부터 이어서 하기 | +918 / −34 |
| [#5526](https://github.com/storytold/filmcraft/pull/5526) | 시작할 때 데모 프로젝트 대신 홈 화면으로 열기. 관리자가 [#5744](https://github.com/storytold/filmcraft/pull/5744)에 제 코드와 시험을 담아 합쳤습니다(공로 표시) | +108 / −21 |
| [#5372](https://github.com/storytold/filmcraft/pull/5372) | 대본을 대본 파일로 내보내기 (`.txt`, `.docx`, `.hwpx`) — 관리자가 이어받아 [#5957](https://github.com/storytold/filmcraft/pull/5957)으로 합쳤습니다(제 커밋 그대로) | +1,259 / −7 |
| [#5614](https://github.com/storytold/filmcraft/pull/5614) | 대본 탭에 "쉼 지우기" 버튼 (설명서에는 있는데 버튼이 없던 기능) | +67 / −2 |
| [#5966](https://github.com/storytold/filmcraft/pull/5966) | 시퀀스에서 미디어가 없는 곳을 골라도 열린 시퀀스를 받아쓰기 | +40 / −16 |
| [#5997](https://github.com/storytold/filmcraft/pull/5997) | 한국어 Windows에서 글꼴 때문에 실패하던 화면 시험 12개 고치기 | +38 / −5 |

### 🔄 검토 중인 PR

| PR | 내용 | 규모 |
|---|---|---|
| [#5371](https://github.com/storytold/filmcraft/pull/5371) | 대본 탭에서 전체 선택·복사, 오른쪽 클릭한 단어 선택 | +316 / −0 |
| [#5616](https://github.com/storytold/filmcraft/pull/5616) | 시퀀스가 쓰는 항목을 지울 때 먼저 묻고, 원하면 클립도 함께 지우기 (되돌리기 한 번) | +372 / −21 |
| [#5620](https://github.com/storytold/filmcraft/pull/5620) | 타임라인에 영상을 끌어 넣을 때: 트랙 머리 위에 놓으면 맨 앞으로, 가장자리에서 자동 스크롤, "덮어쓰기 (Ctrl: 삽입)" 안내 | +333 / −20 |
| [#5624](https://github.com/storytold/filmcraft/pull/5624) | 설정 하나를 바꿀 때마다 하드웨어 디코딩이 다시 켜지던 문제 (가끔 실패하던 시험의 원인) | +150 / −6 |
| [#5848](https://github.com/storytold/filmcraft/pull/5848) | Windows·macOS에서도 남은 메모리를 재서 긴 녹음을 크게 나눠 받아쓰기 — 경계가 줄어 대본이 더 정확해집니다 (40분 강의: 5조각 → 1조각) | +21 / −13 |
| [#5954](https://github.com/storytold/filmcraft/pull/5954) | 긴 녹음을 한 번에 할지 나눠서 할지 고르는 창 | +299 / −4 |
| [craft-i18n#736](https://github.com/storytold/craft-i18n/pull/736) | 한국어 번역: Transcription을 "받아쓰기"로 통일 | +16 / −16 |

## 🧩 craft-libs 기여 (Craft 앱 공용 라이브러리)

FilmCraft의 음성 받아쓰기 엔진이 여러 Craft 앱이 함께 쓰는 공용 라이브러리 `craft-asr`로 옮겨 가면서, 긴 녹음 작업 중 엔진 쪽 개선을 그곳에 따로 제안했습니다.

| PR | 내용 | 규모 |
|---|---|---|
| [craft-libs#6568](https://github.com/storytold/craft-libs/pull/6568) | ✅ **합쳐짐** — 긴 녹음의 큰 버퍼가 메모리에 안 들어가도 프로그램이 죽지 않고 오류로 끝나게 하기 — 관리자 리뷰 3건 반영 | +96 / −33 |
| [craft-libs#6903](https://github.com/storytold/craft-libs/pull/6903) | 🔄 검토 중 — #6568 후속 정리 | +1 / −0 |

- 이슈 [craft-libs#7795](https://github.com/storytold/craft-libs/issues/7795): 긴 침묵 뒤의 문장이 30초 구간째 "말 없음"으로 버려져 받아쓰기에서 빠지는 문제를 보고했습니다.

## 🤖 Orca 기여 (AI 에이전트 협업 도구)

[Orca](https://github.com/stablyai/orca)는 Claude Code·Codex 같은 AI 에이전트 여러 개를 내 구독으로 함께 돌리는 도구입니다(데스크톱·휴대폰·원격).
저는 에이전트들이 위험한 일(지침 변경, 메일 발송, 작업 폴더 밖 파일 삭제 등)을 하기 전에 비밀번호로 저에게 확인받게 해 두었는데, 이 방식을 Orca 기능으로 넣자는 의견을 냈습니다.

| 글 | 내용 | 상태 |
|---|---|---|
| [orca#62926](https://github.com/stablyai/orca/issues/62926) (댓글) | 에이전트가 비밀번호 값은 받지 않고 **맞았는지만** 아는 "확인 전용" 요청을 제안했습니다. 지금 Orca 터미널에 가려진 입력창을 띄워 휴대폰으로 입력하며 쓰는 실제 사례와, 오타를 생각해 3번까지 다시 입력하게 하자는 의견을 보탰습니다 | ✅ 의견 반영됨 |
| [orca#62927](https://github.com/stablyai/orca/pull/62927) | 위 의견을 담은 radut 님의 PR — `orca secret request --verify`: 데스크톱·휴대폰 카드에서 입력하고, 에이전트는 `matched` / `mismatched (tries: n)` / `declined` / `expired` 결과만 받습니다 | 🔄 검토 중 |

<sub>Orca: in [orca#62926](https://github.com/stablyai/orca/issues/62926) I proposed a verify-only secret request (the agent learns only whether a passphrase matched, never the value), shared how I run it today from a masked prompt in an Orca terminal on my phone, and suggested up to 3 tries per request. It is built into [orca#62927](https://github.com/stablyai/orca/pull/62927) (in review).</sub>

## 🛠 만들고 있는 것 — 의견을 기다립니다

제 컴퓨터의 FilmCraft에서는 이미 쓰고 있지만, 원작의 다른 작업이 먼저 들어가야 하거나 아직 다듬는 중이라 PR로 못 낸 기능들입니다.
🗳️ **[투표 게시판에서 쓰고 싶은 기능에 👍를 눌러 주세요](https://github.com/teabacksan/teabacksan/discussions/1)** — 어디에 쓰실지 답글로 남겨 주시면 더 좋습니다. 원작에 제안할 때 근거가 되고, 무엇부터 할지 정하는 데 씁니다.

| 기능 | 지금 상태 | 기다리는 것 / 의견 주실 곳 |
|---|---|---|
| **화자 구분 정확도** — 목소리의 주파수 특징(음높이·포먼트, 목소리 대역, 5.1 센터 채널)으로 등장인물이 많은 영상도 구분 | 영화·애니메이션 2편으로 비교 시험 중 | [#5592](https://github.com/storytold/filmcraft/issues/5592), 긴 파일 처리는 `craft-asr`로 옮겨진 화자 구분([craft-libs#6736](https://github.com/storytold/craft-libs/pull/6736)) 위에 쌓을 예정 |
| **대본 번역** — 내 컴퓨터에서 번역(직접 번역 모델이 없으면 영어를 거쳐 번역), 원하면 온라인 번역, 아무 번역기 결과나 붙여넣기 | 한→일·한→영·일→한·영→한 실제 영상으로 시험 중 | Craft 공용 AI 층에 제안함([craft-ai-integrations#230](https://github.com/storytold/craft-ai-integrations/issues/230)) |
| **원문과 번역 함께 보기 → 자막으로** — 두 줄 자막, `.smi`, 영상 안 자막 트랙 | 설계 중 | 번역이 들어간 뒤. 누구든 이어받으셔도 좋습니다 |
| **용어 힌트** — 이름·전문 용어를 적어 두면 그 철자로 받아쓰기, 분야별 저장 | 사용 중 | FilmCraft가 `craft-asr` 엔진으로 옮겨 가는 것 ([craft-libs#6164](https://github.com/storytold/craft-libs/issues/6164)) |
| **받아쓰기 언어 고르기** — 99개 언어를 자주 쓰는 순서로, 각 언어 고유 이름과 함께 | 사용 중 | 공식판 받아쓰기 창([#5555](https://github.com/storytold/filmcraft/pull/5555))이 12/10 합쳐져, 그 창에 맞춰 다듬는 중 |
| **화자 수·이름 미리 정하기** | 사용 중 | [#5373](https://github.com/storytold/filmcraft/pull/5373)이 합쳐져 정리해 제안할 차례 |
| **긴 녹음 방식 고르기 창** (한 번에 / 나눠서), **조각 크기를 분 단위나 메모리 크기로** 고르기 — 컴퓨터가 감당하는 한 조각을 크게 잡아 경계를 줄이면 대본이 더 정확해집니다 | 방식 고르기 창은 [#5954](https://github.com/storytold/filmcraft/pull/5954)로 제안함, 조각 크기 고르기는 사용 중 | #5954 검토 뒤 조각 크기 고르기 제안, 진행 표시 [#5573](https://github.com/storytold/filmcraft/pull/5573) |
| **대본 드래그 선택 중 자동 스크롤**, 빈 곳 클릭으로 선택 해제 | 사용 중 | [#5371](https://github.com/storytold/filmcraft/pull/5371) 합쳐진 뒤 |
| **어느 OS에서든 메모리 재기** — Windows·macOS·Linux 모두 남은 메모리와 실제 사용량을 재서 조각 크기를 정하고, 예상과 실제를 기록해 맞춰 갑니다 (같은 작업에서 받아쓰기 직전과 최고 사용량을 재 보니, 늘어난 양은 예상보다 약 9% 많았습니다) | 남은 메모리 재기는 [#5848](https://github.com/storytold/filmcraft/pull/5848)로 제안함. 프로그램 자체 메모리를 더하는 보정([#5955](https://github.com/storytold/filmcraft/pull/5955))은 실측해 보니 이중 계산이라 닫았습니다 | 실측이 더 모이면 여유분을 정해 제안 |
| **여러 영상을 한 번에: 파일마다 대본** — 시퀀스에 올린 영상마다 따로 대본을 만들고, 원하면 끝나는 대로 txt·docx·hwpx로 바로 내보내기(파일 이름 규칙·폴더 지정). 앞 영상이 끝나면 바로 저장해서 뒤에서 문제가 생겨도 앞의 대본은 남습니다 | 사용 중 | 대본 내보내기가 [#5957](https://github.com/storytold/filmcraft/pull/5957)로 합쳐져 정리해 제안할 차례 |
| **쉼을 지운 클립을 한 클립처럼 보기** — 쉼 지우기로 잘린 조각들을 타임라인에서 이름 하나·테두리 하나로 묶어 보여 주고(잘린 자리는 아래에 짧은 눈금), Shift를 누르는 동안은 조각을 따로 봅니다. '쉼 되살리기'로 지운 쉼을 다시 살려 원래 한 클립으로 되돌립니다 | 사용 중 (12/14) | 원작에 같은 기능이나 PR이 없는 것을 확인했습니다. 써 보고 쓸 만하면 제안합니다 |
| **대본에 영상 파일 이름 표시** — 여러 영상을 한 시퀀스에서 받아쓰면 영상이 바뀌는 곳마다 파일 이름으로 구분 | 사용 중 | — |

<sub>Work in progress, already used in my own build but waiting on other upstream work: speaker labelling from voice frequency features (pitch, formants, voice band, 5.1 centre channel), local transcript translation with English pivot (optional online services, or paste back any translation), original + translation side by side growing into bilingual / .smi / embedded subtitles, vocabulary hints, a 99-language picker, speaker count and names, a long-recording mode dialog (now proposed as #5954), drag auto-scroll in the transcript, and a one-clip view of the pieces Remove Pauses leaves on the Timeline (with Restore Pauses to make them whole again). **Vote with 👍 for the ones you'd use in [this discussion](https://github.com/teabacksan/teabacksan/discussions/1); it helps me make the case upstream.**</sub>

## 🗺️ 앞으로의 계획

아래 순서는 지금의 생각입니다. **🗳️ [투표 게시판](https://github.com/teabacksan/teabacksan/discussions/1)에서 필요한 기능에 👍를 누르거나 쓰임새·불편한 점을 남겨 주시면, 그 의견으로 우선순위를 다시 정합니다.** 계획에 없는 아이디어도 환영합니다.

<sub>The order below is my current plan; votes and comments in [the discussion](https://github.com/teabacksan/teabacksan/discussions/1) decide what comes first. Ideas not listed here are welcome.</sub>

| 순서 | 할 일 | 내용 |
|---|---|---|
| 1 | **메모리 예상 맞추기 → 조각 크기 PR** | Windows·macOS에서도 남은 메모리를 재는 부분은 [#5848](https://github.com/storytold/filmcraft/pull/5848)로, 한 번에/나눠서 고르는 창은 [#5954](https://github.com/storytold/filmcraft/pull/5954)로 제안했습니다. 받아쓰기 전후 메모리를 실측해 보니 지금 공식이 실제와 가까워(약 9% 차이) 따로 더하던 보정은 접었고([#5955](https://github.com/storytold/filmcraft/pull/5955)), 다음은 조각 크기(분·메모리) 고르기를 제안합니다. 리눅스를 바탕으로 개발하더라도 대부분의 사용자가 쓰는 Windows에서 같은 정확도를 누리게끔 노력하고 있습니다. |
| 2 | **타임라인 ↔ 대본 연결** | 타임라인에서 클립을 고르거나 재생 위치를 옮기면 대본이 그 부분으로 이동하고, 타임라인 위에 마우스를 올리거나 누르면 그 자리의 시간(시:분:초)이 커서 옆에 보이게 합니다. 다듬은 뒤 원작에 제안합니다. |
| 3 | **화자 구분 정확도** | 목소리의 주파수 특징으로 등장인물이 많은 영상도 더 잘 구분하게끔 시험 중입니다([#5592](https://github.com/storytold/filmcraft/issues/5592)). 측정값이 나오면 공유하고 의견을 구합니다. |
| 4 | **여러 영상 받아쓰기 안정성** | 긴 강의 여러 개를 받아쓰다 드물게 꺼지는 원인을 찾고 있습니다. 끝난 영상은 바로 저장되게 해 두었습니다. |
| 5 | **번역 제안** | 내 컴퓨터 번역(영어를 거치는 번역 포함)을 Craft 공용 AI 층에 제안했고([craft-ai-integrations#230](https://github.com/storytold/craft-ai-integrations/issues/230)), 원문·번역 함께 보기와 자막(두 줄 자막, `.smi`, 영상 안 자막 트랙)으로 넓혀 갑니다. |
| 6 | **용어 힌트·파일마다 대본** | 음성 엔진(`craft-asr`) 쪽과 FilmCraft 쪽으로 나눠, 앞선 PR이 합쳐지는 대로 차례로 제안합니다. |

👉 **내가 낸 PR 전체 보기:** [storytold/filmcraft — PRs by teabacksan](https://github.com/storytold/filmcraft/pulls?q=author%3Ateabacksan)

### 왜 고쳤나
- 1시간 42분짜리 한국어 강의를 받아쓰려 했는데, FilmCraft가 "오디오가 없다"는 메시지를 띄우며 멈췄습니다. 원인을 찾아보니 약 23분이 넘는 녹음은 메모리 한계 때문에 처리하지 못하는 문제였습니다.
- 받아쓴 결과를 복사하거나 문서로 꺼낼 방법이 없었습니다. 그래서 한국에서 많이 쓰는 **한글(.hwpx)** 형식까지 내보낼 수 있게 했습니다.
- FilmCraft를 켤 때마다 데모 프로젝트가 열려 불편했습니다. 같은 불편을 말한 이슈가 여러 개 있어, 홈 화면과 빈 프로젝트로 시작하도록 고쳤습니다.

### 함께한 논의
- 공식 배포판에서 음성 받아쓰기(Whisper)를 켜는 논의([#2507](https://github.com/storytold/filmcraft/pull/2507))에 긴 강의를 받아쓰는 실제 사용 사례를 보탰습니다. 2026년 12월, 관리자가 조건부로 공식판 활성화를 승인했습니다.
- 화자 구분이 비슷한 목소리를 합치거나 한 사람을 여럿으로 나누는 문제를 이슈로 남겼습니다([#5592](https://github.com/storytold/filmcraft/issues/5592)). 전문 분야라 무리하게 손대지 않고, 이 분야를 아는 분이 이어받을 수 있게 정리했습니다.

---

<sub>English: I contribute fixes to open-source tools I use. Currently improving speech-to-text transcripts in the FilmCraft video editor: long-recording support, resumable transcription, transcript export (.txt / .docx / .hwpx, merged via #5957), Remove Pauses, and starting on Home instead of the demo project. Speech-engine improvements now go to the shared `craft-asr` library in craft-libs.</sub>
