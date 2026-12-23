# 다국어 동시통역 앱 (한국어 ↔ 8개 언어)

SAS Innovate 2027 현장용 **다국어** 동시통역 모바일 웹앱입니다. 한국어를 영어·일본어·중국어·스페인어·프랑스어·독일어·베트남어·태국어로, 또는 그 반대로 양방향 통역합니다.

- **💬 1:1 대화 모드** — 상대 언어를 고르면 버튼·음성인식·음성출력·번역이 그 언어로 바뀌는 양방향 대화·퀵문구·큰 글씨 보기
- **🎬 실시간 자막 모드** — 강연·외국인 대화·뉴스 방송을 고대비 자막으로: 원문(작게) + 번역(크게)이 문장 단위로 쌓이며 자동 스크롤, 인식 중인 말 실시간 미리보기
- 자막 듣기 언어: 영어 · 일본어 · 중국어 · 한국어(영어로 번역) · 스페인어 · 프랑스어 · 독일어 · 베트남어 · 태국어 9개 + 자동 감지 — **Groq 키가 있으면 9개 언어 모두** Groq Whisper(`whisper-large-v3-turbo`, `language` 명시)로 받아씁니다
- 자막 글자 크기(보통/크게/특대) · 자막 비우기 · 전체 복사 · 실행 중 화면 꺼짐 방지(WakeLock)
- **🎧 자막 음성 듣기(이어폰 TTS)** — 번역이 끝난 문장을 이어폰으로 자동 재생, 자막 한 줄을 탭하면 그 문장만 다시 듣기
- 브라우저 내장 음성인식·음성합성 기반(기본 엔진), 설정에서 OpenAI/Gemini/Groq API 키를 넣으면 AI 통역 모드 사용 가능 — 자막 모드도 같은 엔진으로 번역
- Groq은 카드 등록 없이 무료로 키를 발급받아(하루 1,000회) 가장 빠른 응답으로 통역합니다. 기본 모델 `openai/gpt-oss-120b`
- API 키는 사용하는 기기 브라우저(localStorage)에만 저장되며 서버로 전송되지 않습니다.

## 🌍 다국어 지원 (2026-11-22 확장)

### 공통 언어 테이블

두 모드가 **하나의 언어 표(`LANGS`)** 를 함께 씁니다. 언어별로 앱 키·한글 이름·국기·BCP-47 코드(음성인식·TTS)·MyMemory 코드를 한 곳에서 관리합니다.

| 언어 | 키 | 음성인식·TTS (BCP-47) | MyMemory |
|---|---|---|---|
| 🇺🇸 영어 | `en` | `en-US` | `en` |
| 🇯🇵 일본어 | `ja` | `ja-JP` | `ja` |
| 🇨🇳 중국어 | `zh` | `zh-CN` | `zh-CN` |
| 🇪🇸 스페인어 | `es` | `es-ES` | `es` |
| 🇫🇷 프랑스어 | `fr` | `fr-FR` | `fr` |
| 🇩🇪 독일어 | `de` | `de-DE` | `de` |
| 🇻🇳 베트남어 | `vi` | `vi-VN` | `vi` |
| 🇹🇭 태국어 | `th` | `th-TH` | `th` |
| 🇰🇷 한국어 | `ko` | `ko-KR` | `ko` |

### 💬 1:1 대화 모드

- **상대 언어 선택** — 대화 화면 위쪽 `상대 언어` 드롭다운(기본 영어). 고른 값은 `localStorage`에 저장되어 다음에 열 때도 유지됩니다.
- **한 번에 바뀌는 것** — 하단 버튼(`🇯🇵 일본어로 듣기` / `탭 → 말하면 일본어로`), 음성인식 언어(`ja-JP`), TTS 음성(`ja-JP`), 말풍선 라벨(`한국어 → 일본어`), 입력창 안내 문구, 퀵문구 안내, 빈 화면 안내.
- **텍스트 입력 자동 판별** — 한글이 들어 있으면 `한국어 → 상대 언어`, 없으면 `상대 언어 → 한국어`로 번역합니다. 방향 버튼(`자동 · 한→JA`)을 누르면 `자동 → 한국어→상대 → 상대→한국어` 순으로 직접 지정할 수 있습니다.
- **현장 퀵문구** — 상대 언어가 영어면 저장된 영문을 그대로 즉시 표시·재생. 영어가 아니면 **한국어 뜻(없으면 영문 문장)을 현재 번역 엔진으로 그 언어로 번역**해 말풍선 + TTS로 바로 출력합니다. 기본 8개 문구에는 한국어 뜻이 들어 있어 8개 언어 어디로든 자연스럽게 번역됩니다.
- **큰 글씨 모달·다시 듣기** — 말풍선마다 번역 언어를 기억하므로, 상대 언어를 바꾼 뒤에도 예전 말풍선은 원래 언어로 다시 읽어 줍니다.

### 🎬 실시간 자막 모드

- **2줄 × 5칸 언어 칩** — 390px 폭에서 가로 넘침·줄깨짐 없이 10개(9개 언어 + 🤖 자동)가 모두 보입니다. 1줄: 영어·일본어·중국어·한국어·자동 / 2줄: 스페인어·프랑스어·독일어·베트남어·태국어.
- **번역 엔진 연결** — 기본(MyMemory)·Groq·Gemini·OpenAI 모두 선택한 언어 쌍으로 번역하고, 중국어는 MyMemory 규격에 맞춰 `zh-CN`으로 보냅니다.
- **🎧 듣기 TTS** — 번역문 언어의 BCP-47 코드로 재생합니다. 일본어·스페인어 강연을 들으면 한국어(`ko-KR`) 자막을 읽고, 한국어를 들으면 영어(`en-US`) 자막을 읽습니다.
- **음성인식 미지원 언어 안내** — 기기 크롬이 해당 언어 인식을 지원하지 않으면(`language-not-supported`) 무한 재시도 대신 "설정에서 Groq 키를 넣으면 모든 언어에서 Whisper 인식이 작동한다"는 안내를 띄웁니다.

## 🎧 자막 음성 듣기 — 이어폰 TTS (2026-11-22 추가)

- **🎧 듣기 ON/OFF 토글** — 자막 모드 상단 줄(글자 크기 버튼 옆)에 있습니다. 설정은 기기 브라우저(localStorage)에 저장되어 다음에 열 때도 유지됩니다. 켜면 "이어폰 착용 시 강연 소리와 겹치지 않고 실시간 통역을 들을 수 있습니다" 안내가 뜨고, 목소리 확인용 안내 한 문장을 읽어 줍니다.
- **번역 완료 → 자동 재생** — `🎧 듣기 ON` 이면 번역이 끝난 문장을 `speechSynthesis`로 읽습니다. 속도는 설정의 말하기 속도(`ttsRate`)를 따릅니다.
- **지연 방지(최신성 유지)** — 강연이 빨라 자막이 몰릴 때 음성이 밀리지 않도록 대기열은 **최대 2문장**입니다. 넘치면 오래된 미재생 문장부터 건너뛰고 최신 문장 위주로 재생합니다(현재 읽는 문장은 끝까지 읽음).
- **즉시 중단** — `🎧 듣기 OFF`, `자막 멈춤`, `자막 비우기`, `💬 1:1 대화` 탭 전환 시 `speechSynthesis.cancel()`과 대기열 비우기가 바로 실행됩니다.
- **개별 문장 다시 듣기** — 자막 목록의 문장을 탭하면 그 문장의 번역음만 1회 다시 읽습니다(듣기 OFF 상태에서도 동작).
- 1:1 대화 모드의 TTS·연속 대화 자동 전환과는 별도 경로라 서로 간섭하지 않습니다.
- **이어폰 사용 권장** — 스피커로 들리면 마이크가 그 통역 음성을 강연 소리로 다시 인식할 수 있습니다(토글을 켤 때 같은 안내가 뜨기도 합니다).

## 🎙 CNN 뉴스·TV/PC 스피커·강연장 수음 (2026-11-22 개선)

- **마이크 음량 미터** — 자막 모드 상태 줄에 실시간 음량 막대를 넣어 마이크가 실제로 소리를 잡고 있는지 바로 확인합니다. Whisper(자동 감지) 모드는 스트림을 `AnalyserNode`로 직접 분석하고, Web Speech 모드는 같은 마이크를 두 번 열면 안드로이드에서 충돌하므로 `MIC / 수음 / 말소리 / 무음` 배지로 상태를 보여 줍니다.
- **연속 발화 자동 끊기 번역** — CNN 앵커처럼 쉼 없이 말해 `isFinal`이 오지 않아도, 인식 중인 문장(interim)이 80자(영어 기준) 이상 쌓이거나 3.5초 넘게 확정되지 않으면 앞부분을 즉시 번역해 자막으로 올립니다. 이미 올린 앞부분은 기억해 두었다가 뒤따르는 확정 결과에서 덜어내 중복 번역이 생기지 않습니다.
- **무응답 자동 복구** — 8초 넘게 인식 결과가 끊기면 인식을 `abort()` 하고 새로 시작해, 안드로이드 크롬에서 `continuous` 인식이 조용히 멈추는 문제를 완화했습니다.
- **스피커 수음 품질** — `echoCancellation:false`, `noiseSuppression:false`, `autoGainControl:true`로 마이크를 열어 TV·PC·강연장 스피커 소리를 브라우저가 "배경 잡음"으로 지우지 않게 했습니다.
- **무음 청크는 API 호출 생략** — 4~6초 청크의 RMS 평균이 무음이면 Whisper에 보내지 않아 "Thank you", "MBC 뉴스" 같은 헛번역이 생기지 않습니다. 말이 이어지는 중에는 쉬는 지점에서 청크를 끊어 단어 잘림을 줄입니다.
- 그 밖에 대기 화면에 "같은 폰에서 재생 중인 영상 소리는 안드로이드 정책상 잡히지 않는다"는 안내를 넣었고, Groq 키가 없을 때는 "Groq 키를 넣으면 모든 언어에서 고정밀 Whisper 인식이 작동한다"는 안내 줄을 보여 줍니다.

## 🎬 자막 정확도 개선 — 전 언어 Whisper · 문장 단위 · 문맥 교정 (2026-11-22)

- **전 언어 Whisper 우선** — `설정 → Groq` 키가 있으면 `🎬 실시간 자막`의 **모든 듣기 언어**(영어·일본어·중국어·한국어·스페인어·프랑스어·독일어·베트남어·태국어, 그리고 🤖 자동)가 `MediaRecorder` 녹음 → Groq Whisper 경로를 탑니다. 개별 언어를 고르면 `FormData`에 `language: 'en' | 'ja' | 'zh' | 'ko' | 'es' | 'fr' | 'de' | 'vi' | 'th'`를 명시합니다. 키가 없을 때만 기기 `SpeechRecognition`으로 대신합니다.
- **Whisper prompt 문맥 이어 주기** — 청크를 보낼 때 직전 확정 문장의 끝부분(최대 180자)을 `prompt`로 함께 보내 고유명사·용어 표기를 이어 갑니다.
- **문장 단위(Sentence-by-Sentence) 버퍼링** — 인식 텍스트는 곧바로 자막이 되지 않고 `pendingSentenceBuf`에 쌓입니다. 문장 종결 부호(`. ? ! 。 ？ ！`)가 나오면 **완결된 문장만** 번역 큐로 넘기고, 남은 꼬리는 하단 `인식 중` 줄에 머물렀다가 다음 청크와 이어 붙습니다. 소수점(3.5)·약어(Mr. U.S.)는 문장 끝으로 보지 않습니다.
- **강제 flush** — 문장 부호 없이 160자(한국어·일본어·중국어 90자)를 넘거나, 4초 넘게 새 단어가 없고 무음이 이어지면 그때까지 쌓인 꼬리를 자연스러운 경계에서 끊어 올립니다(지연이 쌓이지 않게).
- **Whisper 환각·중복 필터** — 무음 구간의 대표 환각(`Thank you.`, `MBC 뉴스`, `시청해주셔서 감사합니다`, `자막 제공`, `Subtitles by` 등)과 직전 청크와 100% 중복되는 텍스트, 같은 문구의 반복을 걸러냅니다.
- **문맥 기반 오인식 교정** — 번역할 때 **직전 확정 자막 2문장(원문+번역문)** 을 시스템 프롬프트의 문맥으로 함께 넘깁니다. 프롬프트에는 "이 텍스트는 실시간 음성인식(ASR) 결과이므로 동음이의어·고유명사·발음 오인식이 섞일 수 있으니, 앞선 문맥과 전체 문장 의미로 오인식 단어를 바로잡아 자연스러운 자막 한 문장으로 번역하라"는 지침이 들어가고, 출력은 설명·따옴표 없는 번역 문장 하나입니다. (자막 UI에는 교정된 원문을 따로 노출하지 않아 화면이 깔끔합니다.)
- **회귀 없음** — `💬 1:1 대화`, 9개 언어, `🎧 듣기` TTS(최신 2문장), 퀵문구 편집, 엔진 전환은 그대로 동작합니다.

## 🎙 1:1 말하기 안드로이드 중복·정확도 수정 (2026-12-06)

- **증상** — 안드로이드(삼성 인터넷·크롬)에서 천천히 말하면 같은 말이 계속 겹쳐 인식되고(`"I'm I'm thinking I'm having trouble hearing ..."`, `"발음을 발음을 좀 잘못 알아듣는 ..."`) 인식률까지 떨어졌습니다. `SpeechRecognition.continuous = true`로 계속 들으면 엔진이 앞서 들은 말을 다시 결과에 넣어 보내기 때문입니다.
- **단발 인식(continuous = false)** — 한 번에 한 토막만 듣고, 세션이 끝날 때 그 세션의 **최종 문장 1개**(없으면 마지막 interim 1개)만 `segments[]`에 넣습니다. `ev.results`를 모두 더하지 않으므로 한 세션 안의 중복이 0이 됩니다.
- **이어 듣기** — 세션이 끝나도 말 끝 무음 대기(기본 2.2초, 설정에서 1.5/3.5초·수동)가 끝나기 전이면 다음 세션을 60ms 뒤 자동으로 열어 이어 듣습니다. 말이 끊긴 채로는 통역하지 않습니다.
- **세션 사이 중복 제거** — 새 토막이 직전 문장과 같거나 앞/뒤 일부(`prev.endsWith(new)`·`new.startsWith(prev)`)면 버리고, 겹치는 끝/앞은 한 번만 남겨 잇습니다. 한 문자열 안에서 같은 구절이 반복되면 한 번만 남깁니다(한글 낱말 강조 반복은 유지).
- **TTS 에코 차단** — `speechSynthesis.speaking` 중에는 인식을 시작하지 않고, 앱이 읽기 시작하면 듣던 세션을 멈췄다가 재생이 끝나면 다시 듣습니다.
- **Groq Whisper 받아쓰기(선택)** — 설정 → Groq에 키가 있으면 `🎙 1:1 말하기 끝 판단` 아래에 `Groq Whisper로 받아쓰기` 스위치가 나타납니다(기본 꺼짐). 켜면 마이크 버튼이 녹음 → 무음 대기 또는 버튼 재탭으로 멈춤 → `whisper-large-v3-turbo`에 언어를 지정해 받아쓰고 통역합니다. 시끄러운 곳·먼 거리에서 유용합니다. (→ 2026-12-18 업그레이드에서 `1:1 음성인식 방식` 설정으로 대체 — 아래 절 참고)
- **회귀 확인** — 텍스트 번역, 자막 모드, 언어 전환, 수동 끝내기, 재탭 즉시 통역, 390px 레이아웃 모두 콘솔 오류 0건으로 확인했습니다.

## 🎙 1:1 대화 Whisper 업그레이드 (B · 2026-12-18)

- **1:1 음성인식 방식 선택** — 설정에 `1:1 음성인식 방식`이 생겼습니다: `자동 (Groq Whisper 우선)`(기본) / `브라우저 기본`.
  - **자동**: Groq API 키(`gsk_…`)가 있고 녹음(MediaRecorder·Web Audio)이 가능한 브라우저이면 `한국어로 말하기`/`상대 언어로 말하기` 버튼이 기존 `SpeechRecognition` 대신 마이크를 녹음해 **Groq Whisper**(`whisper-large-v3-turbo`)로 전사합니다. 키가 없거나 녹음이 안 되는 환경이면 자동으로 기존 기기 음성 인식으로 폴백합니다.
  - **브라우저 기본**: Groq 키가 있어도 기기 음성 인식(SpeechRecognition)만 씁니다.
- **전사 요청** — `POST https://api.groq.com/openai/v1/audio/transcriptions` (FormData): `model=whisper-large-v3-turbo`, `language=ko|en|ja|zh|es|fr|de|vi|th`, `prompt`=직전 대화 문맥(같은 언어 최근 발화 끝 180자). 받아쓴 문장은 기존 번역 파이프라인(기본/OpenAI/Gemini/Groq)으로 넘어가 말풍선 + TTS로 재생됩니다.
- **녹음 종료 UX** — ① 버튼 재탭 → 즉시 종료·전사·번역, ② 말을 시작한 뒤 **무음 1.8~2.2초**(설정의 '말하기 끝 판단'과 연동: 빠르게 1.8초 · 보통 2.2초 · 여유 3.5초 · 수동=버튼으로만)가 이어지면 자동 종료. 말을 시작하기 전에는 무음으로 끊지 않고(보호), 8초 동안 말이 없을 때만 '말소리 없음'으로 끝냅니다. 최대 녹음 30초.
- **녹음 중 표시** — 실시간 음량 게이지(AnalyserNode RMS) + 상태 알약 `듣는 중… 다 말하면 탭하거나 잠시 멈추세요` → `Whisper 인식 중…` → `번역 중…`. 트레이에는 남은 무음 시간(`2.2초`)이 카운트다운됩니다.
- **무음·초단기 녹음은 API 호출 없음** — 0.35초 미만이거나 음량이 말소리 문턱(RMS 0.018)에 못 미치면 Groq API를 부르지 않고 `말소리가 감지되지 않았습니다` 안내.
- **저장값 호환** — 새 설정 `talkAsr`(auto/browser)가 추가되고 예전 `talkWhisper` 값은 마이그레이션됩니다. 기존 키(`kim_sdc_interpreter_v1`)·퀵문구·9개 언어·자막 모드는 그대로입니다.

## 🎙️ AI 직통 — 유료 실시간 음성 통역 (A · OpenAI Realtime API WebRTC / Gemini Live WebSocket · 2026-12-18)

- **새 모드 탭 `🎙️ AI 직통`** — 상단 탭이 `1:1 대화 | 🎬 자막 | 🎙️ AI 직통` 3개가 됐습니다(390px 한 줄).
- **무엇인가** — OpenAI Realtime API와 브라우저 WebRTC로 직접 연결해, AI가 음성을 **직접 듣고 한국어 ↔ 상대 언어로 곧바로 통역해 말합니다**. Whisper·번역엔진·TTS를 거치지 않는 유료 선택 기능이며, **유료 실시간 API 사용 · 크레딧 소모** 배지가 화면 상단에 항상 표시됩니다.
- **설정 (설정 → 🎙️ AI 직통)** — OpenAI API 키(번역 엔진의 OpenAI 키와 공용), 실시간 모델(`gpt-realtime-2.1` 기본 · `gpt-realtime-2.1-mini` · `gpt-realtime-2` · `gpt-realtime-1.5` · `gpt-realtime`), AI 목소리(`marin` 기본 등 7종). OpenAI 키가 없으면 AI 직통 탭은 "설정에서 OpenAI API 키를 넣으면 사용할 수 있어요" 안내와 `⚙️ 설정 열기` 버튼만 보여 줍니다.
- **공식 연결 흐름 (GA Realtime, 2026-12 문서 기준)**
  1. `POST https://api.openai.com/v1/realtime/client_secrets` (Bearer: 사용자의 OpenAI 키) — body `{ expires_after: { anchor:'created_at', seconds:120 }, session: { type:'realtime', model, instructions, output_modalities:['audio'], audio: { input: { noise_reduction:{type:'near_field'}, transcription:{model:'gpt-realtime-whisper'}, turn_detection:{type:'server_vad', threshold:0.5, prefix_padding_ms:300, silence_duration_ms:800, create_response:true, interrupt_response:true} }, output:{ voice } } } }` → `{ value:'ek_…', session }`
  2. `RTCPeerConnection`(+STUN) + 마이크 트랙 + 데이터 채널 `oai-events` → SDP offer
  3. `POST https://api.openai.com/v1/realtime/calls` (`Authorization: Bearer ek_…`, `Content-Type: application/sdp`, body=SDP offer) → SDP answer → `setRemoteDescription`
  4. 데이터 채널 이벤트: `session.created`, `input_audio_buffer.speech_started/stopped`, `conversation.item.input_audio_transcription.delta/completed`, `response.created`, `response.output_audio_transcript.delta/done`(preview 이름 `response.audio_transcript.*` 도 수용), `response.done`, `error`
  - 입력 전사 모델이 세션 설정에서 400으로 거부되면 `gpt-4o-mini-transcribe` → 전사 없이 순서로 자동 재시도합니다. WebRTC는 SDP가 오디오 포맷을 협상하므로 `audio.format`은 보내지 않습니다.
- **통역 전용 instructions** — 전문 동시통역사. 한국어면 자연스러운 상대 언어 구어체로, 상대 언어면 자연스러운 한국어(해요체)로. **통역문만** 말하고 잡담·인사·설명·되묻기 금지, 원문 반복 금지, 질문은 답하지 말고 통역만, 1인칭·어조 유지, 숫자·고유명사·SDC 용어 글로서리 유지.
- **대화 말풍선** — 데이터 채널로 오는 사용자 발화 원문(입력 전사)과 AI 통역문을 기존 대화창 스타일 말풍선(`.msg/.bubble`)으로 실시간 스트리밍 표시(한글이면 한국어→상대 언어 `out`, 아니면 상대 언어→한국어 `in`; `AI` 태그·복사 버튼). 입력 전사가 응답보다 늦게 와도 말풍선 1개로 합칩니다.
- **과금 안전장치**
  - 상단 배지 `유료 실시간 API 사용 · 크레딧 소모`(연결 중에는 빨간 점 펄스)
  - 경과 시간 `00:00`(mm:ss) 타이머 + 상단·하단 `통역 종료` 버튼
  - **무음/비활성 3분** 경과 시 자동 연결 해제(2분 30초부터 `무음 자동 종료 mm:ss` 표시)
  - 다른 모드 탭 이동 · 상대 언어 변경 · 앱이 백그라운드로 숨겨질 때(`visibilitychange`) 즉시 종료
  - 오류 안내: 401 키 오류, 403 권한, 404 모델, 429 `insufficient_quota`(크레딧·Billing), 일반 429(한도), 400 세션 설정, 네트워크/WebRTC 실패를 원인별 한국어로
- **요금 참고(2026-09 공개 단가, 100만 토큰당)** — `gpt-realtime-2.1` 오디오 입력 $32·출력 $64, `gpt-realtime-2.1-mini` $10·$20. ChatGPT 구독과 API 요금은 별도입니다.
- **검증 범위** — 실제 OpenAI 키가 없는 환경이라 실연결은 테스트하지 못했고, `client_secrets`/`calls`/이벤트 흐름은 Playwright 모의(route + mock RTCPeerConnection + `__interpreter.ai.event` 주입)로, 1:1 Whisper 흐름은 모의 Whisper·번역 응답과 가짜 오디오 레벨로 검증했습니다.

## 🎙️ AI 직통 — Gemini Live 선택 (공급자 선택 · 2026-12-18 추가)

- **OpenAI와 Gemini 중 선택** — `🎙️ AI 직통` 탭의 `.ai-prov` 선택 줄(`OpenAI Realtime | Gemini Live`)과 `설정 → 🎙️ AI 직통 → 직통 엔진`(`OpenAI (Realtime) / Google Gemini (Live)`)에서 직통 엔진을 고릅니다(`settings.realtimeProvider`: `openai` 기본 / `gemini`). 연결 중에는 변경이 잠깁니다.
- **Gemini API 키는 공용** — AI 직통의 Gemini 키 칸(`aiGeminiKey`)은 번역 엔진의 Gemini API 키(`geminiKey`·`settings.geminiKey`)와 같은 값입니다. 키가 없으면 "설정에서 Gemini API 키를 넣으면 사용할 수 있어요"와 `⚙️ 설정 열기`(Gemini 키 칸으로 포커스).
- **Gemini Live 모델·목소리** — 모델 기본 `gemini-live-1`(권장) · `gemini-4-live` · `gemini-3.8-live`. 연결할 때 `GET /v1beta/models?pageSize=200`의 `supportedGenerationMethods`로 이 키가 실제 지원하는 `bidiGenerateContent` 모델만 추려 드롭다운을 갱신하고(전사·번역·duplex 모델 제외, 10분 캐시), 고른 모델이 목록에 없으면 쓸 수 있는 모델로 자동 변경해 연결합니다. 목소리 12종(`Kore` 기본 · `Puck` · `Charon` · `Fenrir` · `Aoede` · `Zephyr` · `Leda` · `Orus` · `Schedar` · `Algieba` · `Achernar` · `Sulafat`).
- **공식 연결 흐름 (BidiGenerateContent WebSocket · v1beta, 2026-12 문서 기준)**
  1. `wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key=…`
  2. 연결 첫 메시지 `{ setup: { model:'models/gemini-live-1', generationConfig:{ responseModalities:['AUDIO'], speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName }, systemInstruction:{parts:[{text}]}, realtimeInputConfig:{ automaticActivityDetection:{ disabled:false, startOfSpeechSensitivity:'START_SENSITIVITY_HIGH', endOfSpeechSensitivity:'END_SENSITIVITY_HIGH', prefixPaddingMs:300, silenceDurationMs:800 }, activityHandling:'START_OF_ACTIVITY_INTERRUPTS' }, inputAudioTranscription:{}, outputAudioTranscription:{}, contextWindowCompression:{ slidingWindow:{} }, sessionResumption:{} } }`
  3. `setupComplete` 뒤에만 마이크 PCM16 16kHz(`ScriptProcessor`→48k/16k 평균 다운샘플→base64)을 `{ realtimeInput: { audio: { data, mimeType:'audio/pcm;rate=16000' } } }`로 연속 전송
  4. 응답: `serverContent.outputTranscription`(조각 누적) → 말풍선 스트리밍, `serverContent.modelTurn.parts[].inlineData` 24kHz PCM16(base64) → `AudioBuffer(24kHz)` 재생 큐(끊김 없이 이어 재생)
  5. `serverContent.interrupted` → 재생 큐(`stop`) 즉시 비움 + 진행 중 말풍선을 지금까지 문장으로 확정. `turnComplete` → 말풍선 확정·대기 정리. `inputTranscription`(조각)/`interimInputTranscription`(미리보기)은 순서가 보장되지 않아도 말풍선 1개로 합침(늦게 온 조각은 같은 말풍선에 이어 붙임)
  6. `sessionResumptionUpdate.newHandle` 보관, `goAway` 뒤 연결이 닫히면 SessionResumption 핸들로 자동 재연결(상태·타이머·말풍선 유지, 최대 2회). `contextWindowCompression`으로 15분 세션 한도 대응
- **지침·안전장치 공통** — 통역 지침(`rtInstructions`)·3분 무음 자동 종료·경과 타이머·`통역 종료`·탭 이동/백그라운드 즉시 종료·마이크 권한 안내를 OpenAI와 공유. Gemini 배지는 `Gemini Live · 무료 티어 한도 있음 · 초과 시 유료`.
- **오류 안내(한국어)** — 400 키 오류, 401 인증, 403 Live API 권한, 404 모델, 429 `RESOURCE_EXHAUSTED`(무료 티어 한도·유료 결제 안내), `bidiGenerateContent` 모델 없음, WebSocket 핸드셰이크 실패(1006), 서버 429/1008 종료.
- **검증 범위** — Gemini 키가 없는 환경이라 실연결은 모의 WebSocket(mock `WebSocket` + `GET /v1beta/models` route)으로 핸드셰이크·setup·16kHz 업링크·24kHz 재생 큐·전사/인터럽트/재개·오류를 검증했습니다.

## 🔊 AI 직통 출력 모드 — 양쪽 | 한쪽(큰 한글 자막) | 🎧 이어폰 좌우 | 🎧 나만듣기 (2026-12-18)

- **4가지 모드 선택(1행 4칸 · 컬러 바)** — `🎙️ AI 직통` 화면의 출력 모드 버튼 4개(`양쪽 출력 | 한쪽 출력 | 🎧 이어폰 좌우 | 🎧 나만듣기`, 390×844에서 **한 줄 4칸**)에서 고르고, 값은 `settings.aiEarphoneMode`(`'off'` 기본 · `'oneway'` · `'split'` · `'private'`)로 `localStorage`(`kim_sdc_interpreter_v1`)에 저장·유지됩니다. 예전 `이어폰1`·`이어폰2` 숫자 표기는 삭제했습니다. **통역 연결 중에도 실시간 전환**됩니다(OpenAI Realtime · Gemini Live 공통).
- **위 엔진 바와 색상 구분** — 위 엔진 선택 바(`OpenAI Realtime | Gemini Live`)는 기존 회색 트랙 + 흰색 선택 알약 그대로 두고, 아래 출력 모드 바는 **모드별 컬러 트랙(틴트 배경 + 컬러 테두리)과 진한 컬러 솔리드 선택 알약(흰 글씨)**으로 바꿔 두 줄의 역할이 한눈에 구분됩니다. 색은 모드별로 **양쪽 출력=인디고 · 한쪽 출력=보라 · 🎧 이어폰 좌우=청록 · 🎧 나만듣기=초록**이고, 비선택 버튼도 같은 계열의 짙은 컬러 글씨입니다. 안내 문구와 큰 자막 카드 색도 같은 계열을 따릅니다.
- **양쪽 출력 (`off`)** — 한국어·외국어 통역을 모두 `pan = 0`(양쪽)으로 재생합니다.
- **한쪽 출력 (`oneway`)** — 이어폰 없이 폰 1대만 놓고 대화하는 용도. **한국어 통역**(상대 외국어 → 한국어)은 **AI 음성을 무음**(master `GainNode gain = 0`)으로 막고 화면 아래 **큰 자막 카드**(`#aiBig` · 26px `한국어` 자막 · 헤더 `🔊 한쪽 출력 · 한글 자막`)에 크고 또렷하게 표시합니다. **외국어 통역**(내 한국어 → 상대 언어)은 **스피커 소리로 정상 출력**(`pan = 0`, 앱 출력 음량 게인)하고 큰 자막 카드는 숨깁니다. 선택하면 `🔊 한쪽 출력 ON — 한국어 통역은 소리 없이 큰 한글 자막으로, 외국어 통역은 스피커 소리로 나갑니다` 안내가 표시됩니다. 카드의 **`🔊 크게 듣기`** 버튼은 무음으로 막은 한국어 통역문을 `ko-KR` 음성(TTS)으로 읽어 줍니다.
- **이어폰 좌우 (`split`)** — 이어폰 한쪽씩 나눠 끼는 용도. **한국어 통역**(상대 외국어 → 한국어)은 왼쪽 `L`(`pan = -1`), **외국어 통역**(내 한국어 → 상대 언어)은 오른쪽 `R`(`pan = +1`). 선택하면 `🎧 이어폰 좌/우 분리 ON — 왼쪽(L): 한국어 통역 · 오른쪽(R): 외국어 통역 (이어폰 한쪽씩 나눠 끼세요)` 안내가 표시됩니다. 좌우 분리는 2채널 `ChannelMergerNode` + 좌/우 `GainNode`로 직접 제어합니다(아래 ‘이어폰 좌우 무음 수정’ 절).
- **이어폰 나만듣기 (`private`)** — **한국어 통역은 정상 소리**(`pan = 0`)로 듣고, **외국어 통역은 AI 음성을 무음**(master `GainNode gain = 0`)으로 막은 대신 화면 아래 **큰 자막 카드**(`#aiBig` · 23px 강조 · 헤더 `🎧 이어폰 · 상대에게 보여주세요`)로 외국어 통역문을 실시간 표시해 상대방이 바로 읽을 수 있게 합니다. 카드의 **`🔊 크게 듣기`** 버튼은 무음으로 막은 문장을 상대 언어 음성(TTS, 예: `en-US`)으로 읽어 줍니다. 한국어 통역으로 바뀌면 자막 카드는 자동으로 숨고 소리가 돌아옵니다.
- **한쪽 출력 ↔ 이어폰 나만듣기 방향 비교** — `oneway`는 **한국어 통역(`-1`)을 무음 + 한글 자막**으로, `private`는 **외국어 통역(`+1`)을 무음 + 외국어 자막**으로 막습니다(서로 반대 방향).
- **언어 방향 판별(패닝/무음 시점)** — 직전 사용자 발화 전사(`inputTranscription` / `input_audio_transcription`)에 한글이 있으면 이번 AI 응답은 **외국어 통역**(`+1`)으로 즉시 설정하고, 한글 없는 외국어면 **한국어 통역**(`-1`)으로 설정합니다. 이어서 AI 응답 자막(`outputTranscription` / `response.output_audio_transcript.*`)이 들어오면 한글이면 `-1`, 알파벳·가나·한자 등 다른 언어 글자면 `+1`로 한 번 더 보정합니다.
- **출력 파이프라인** — (2026-12-19 수정, 아래 절 참고)
  - **Gemini Live**: 24kHz 출력 `AudioContext`에 `ChannelMergerNode(2)` + 좌/우 `GainNode`(기본) → master `GainNode` → `destination`. `ChannelMergerNode`가 없는 브라우저만 `StereoPannerNode`로 폴백합니다.
  - **OpenAI Realtime**: `<audio>`는 `srcObject = remoteStream`, `muted = false` · `volume = 0`, `play()`로 스트림을 활성 유지(멈춤 방지 · 소리는 0)하고 `AudioContext.createMediaStreamSource(remoteStream) → ChannelMergerNode(2)+좌/우 GainNode(기본) → master GainNode → destination`으로 재생합니다. `ChannelMergerNode`가 없으면 `StereoPannerNode` 폴백, `AudioContext` 연결이 안 되는 브라우저는 `<audio>`로 안전 폴백하며, 이때는 `volume = 앱 음량`을 따릅니다.
- **검증** — Playwright 모의(가짜 마이크·모의 WebRTC/Gemini WS·모의 오디오)로 390×844에서 4모드 **1행 4칸 버튼**(4버튼 동일 Y·같은 폭·글자 잘림 0)·숫자 1/2 미포함·가로 넘침 0·**엔진 바(회색/흰색)와 출력 모드 바(컬러 트랙/컬러 알약) 색상 구분 및 4모드 별 색**, 저장 유지(새로고침), OpenAI·Gemini 양쪽에서 한국어 통역 `L=1·R=0` / 외국어 통역 `L=0·R=1` / off `L=1·R=1`(ChannelMerger 2채널), 이어폰 좌우·이어폰 나만듣기의 무음 `GainNode 0` · 큰 자막 · `🔊 크게 듣기`, 한쪽 출력의 한국어 통역 무음 + 큰 한글 자막 + `ko-KR` `🔊 크게 듣기` / 외국어 통역 `Gain = 1` + 자막 숨김 / 실시간 모드 전환, ChannelMerger 미지원 시 StereoPanner 폴백·둘 다 없을 때 가운데 출력/<audio> 폴백, 모노 장치(`maxChannelCount < 2`) 안전 폴백과 `suspended` 시 자동 `resume()`까지 확인했습니다(실기기 실연결은 미검증).
- **예전 저장값** — 이전 불리언 `aiEarphoneSplit: true`가 저장돼 있으면 `aiEarphoneMode: 'split'`으로 자동 이전하고, 기존 `'off'`/`'split'`/`'private'` 값도 그대로 유효합니다.

## 🔊 AI 직통 출력 음량 슬라이더 (2026-12-19)

- **배경** — 안드로이드 크롬에서 마이크와 실시간 음성 출력을 함께 쓰면 OS가 '통화(In-Communication)' 볼륨으로 재생해 **기기 볼륨을 최소로 내려도 소리가 크게** 들리고 기기 볼륨 버튼으로 잘 조절되지 않습니다. 그래서 `🎙️ AI 직통` 화면에 **앱 자체 출력 음량 슬라이더(0~100%)**를 추가했습니다.
- **위치** — 출력 모드 4버튼 바(`.ai-ear-seg`) 바로 아래, 안내 문구 위의 한 줄 바(`#aiVol` · `🔊` 음소거 아이콘 · `−` · 슬라이더 · `+` · `65%` 표시). 390×844에서 한 줄로 들어가고 가로 넘침이 없습니다.
- **값·커브** — `settings.aiVolume`(0~100 정수, `step = 5`, 기본 **65**)로 `localStorage`(`kim_sdc_interpreter_v1`)에 저장·복원되며, 비정상 값(빈 값·문자·범위 밖)은 0~100으로 클램프합니다. `0`은 완전 무음, `100`은 기존 최대치 `1.0`입니다. 청감(데시벨)에 맞게 **제곱 커브**를 씁니다 — `aiVolumeRatio() = aiVolume / 100`, `aiVolumeGain() = ratio²`(50% → 0.25, 20% → 0.04, 기본 65% → 0.4225 ≈ -7.5dB)라서 작은 볼륨 구간(10~40%)을 아주 부드럽게 줄일 수 있습니다.
- **무음 구간 우선** — `rtOutputMuted()`(한쪽 출력의 한국어 통역 · 나만듣기의 외국어 통역)가 true이면 슬라이더를 100%로 올려도 게인은 항상 `0`입니다.
- **적용 파이프라인** — `rtApplyPan()`에서 Gemini Live master `GainNode`(`RT.gGain`)와 OpenAI Realtime `GainNode`(`RT.oaiGain`)에 `aiVolumeGain()`을 넣고, OpenAI `<audio>` 폴백에서는 `RT.audioEl.volume = aiVolumeGain()`을 적용합니다. 슬라이더 `input` 이벤트마다 `setAiVolume()` → `rtApplyPan()`을 호출해 **통역 중에도 즉시** 음량이 바뀝니다.
- **조작** — `−`/`+` 버튼은 5%씩, 아이콘(🔊/🔉/🔇)을 탭하면 음소거와 직전 음량 복원을 토글합니다(0%면 🔇 · 빨간 강조, 30% 이하면 🔉).
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`에 슬라이더 표시(390×844 한 줄·넘침 0·기본 65%), `50%→0.25 · 20%→0.04 · 0%→0 · 100%→1.0` 실시간 반영(OpenAI Realtime · Gemini Live · `<audio>` 폴백), 무음 구간에서 100%로 올려도 게인 0 유지, `−`/`+`·음소거 토글, 새로고침 저장 유지, 비정상 저장값 클램프(250→100 · -20→0), 콘솔 오류 0을 추가했습니다(실기기 실연결은 미검증).

## 📐 AI 직통 자막 공간 확대 — 언어 쌍 줄 삭제 · 모델 배지 상단 이동 · 모드 안내 2초 자동 숨김 (2026-12-19)

- **언어 쌍 줄 삭제** — `🎙️ AI 직통` 화면에서 `🇰🇷 한국어 ⇄ 🇺🇸 영어` 줄(`.ai-pair` · `#aiPair`)을 없앴습니다. 상대 언어는 이미 상단 `상대` 선택 칸(`#partnerSel`)에 그대로 표시·선택되며, 시작 전 안내 문구의 상대 언어 문장(`#aiIntroPartner`)도 그대로입니다.
- **모델 버전 배지 상단 우측 이동** — 예전 언어 쌍 줄 오른쪽 끝에 있던 모델 배지 `#aiModelChip`(예: `gpt-realtime-2.1`, `gemini-live-1`)을 **상단 상태 줄(`.ai-top`)의 우측**, 상태 문구(`유료 실시간 API 사용 · 크레딧 소모` / `Gemini Live · 무료 티어 한도 있음 · 초과 시 유료`) 오른편으로 옮겼습니다. 통역 중에는 `[상태 문구] [모델 배지] [타이머] [통역 종료]` 순서로 한 줄에 놓이며, 상태 문구만 말줄임표로 줄어들고 모델 배지는 글자가 잘리지 않습니다.
- **모드 안내 배너 2초 자동 숨김** — 출력 모드(`한쪽 출력` · `🎧 이어폰 좌우` · `🎧 나만듣기`)를 누르면 나오던 안내 배너(`#aiEarGuide`)가 이제 **선택한 순간에만 2초(2000ms) 보였다가 사라집니다**(`.ai-ear.guide-on` 클래스 + `setTimeout`). 사라지면 말풍선 영역이 위로 넓어집니다. 다른 모드를 연달아 누르면 이전 타이머를 취소하고 새로 2초를 세며, `양쪽 출력`을 누르면 즉시 숨깁니다. 같은 모드 버튼을 다시 눌러도 다시 2초 보입니다. 새로고침·첫 로드 때는 저장된 모드가 있어도 **숨김 상태로 시작**하고, 모드 버튼 색·큰 자막·저장값은 그대로 유지됩니다.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`에 언어 쌍 줄 삭제·모델 배지 상단 상태 줄 우측 이동(390×844 겹침 0·글자 잘림 0·가로 넘침 0), 통역 중(OpenAI·Gemini) 한 줄 정렬, 안내 배너 즉시 표시 → 약 2초 뒤 자동 숨김 → 자막 영역 확장, 연속 선택 타이머 리셋, 같은 모드 재선택·양쪽 출력 즉시 숨김, 새로고침 뒤 숨김 시작을 추가했습니다. 대표 스크린샷은 `downloads/kr-en-interpreter/mobile_ai_compact_390x844.png`입니다.

## 🎧 이어폰 좌우 무음 수정 — ChannelMergerNode(2)+좌/우 GainNode 우선 · 모노 장치 안전 폴백 (2026-12-19)

- **증상** — 안드로이드 실기기에서 `🎧 이어폰 좌우(split)`로 두면 **이어폰 좌우에서 소리가 아예 안 들림**. `나만듣기`·`양쪽 출력`(`pan = 0`)에서는 소리가 정상이었습니다.
- **원인** — `split`에서 쓰던 `StereoPannerNode`의 `pan = -1 / +1`이 안드로이드 크롬 통화 오디오 세션(블루투스 HFP 등)에서 한쪽 채널을 통째로 떨어뜨려 무음이 됐습니다.
- **수정**
  - `glOutCtx()`(Gemini Live)와 `rtOaiRemoteAudio()`(OpenAI Realtime) 모두 **`ChannelMergerNode(2)` + 좌(`gPanL`/`oaiPanL`)·우(`gPanR`/`oaiPanR`) `GainNode`** 로 L/R 채널을 직접 제어합니다(`RT.gMode`/`RT.oaiMode` = `'merge'`). `ChannelMergerNode`가 없는 브라우저만 `StereoPannerNode` 폴백(`'panner'`).
  - `ac.destination.maxChannelCount >= 2`일 때 `ac.destination.channelCount = 2`를 명시합니다.
  - 게인 규칙 — `v = 0` → **L=1.0, R=1.0** · `v < 0`(한국어 통역) → **L=1.0, R=0** · `v > 0`(외국어 통역) → **L=0, R=1.0**. 어느 값이든 양쪽이 동시에 0이 되지 않습니다. `glPlayChunk()`의 모노 1채널 버퍼와 OpenAI `createMediaStreamSource(stream)`(스테레오 입력은 각 게인에서 모노 다운믹스) 모두 두 `GainNode`에 연결합니다.
  - **모노 통화 장치 안전 폴백** — `ac.destination.maxChannelCount < 2`(블루투스 HFP 모노 통화 모드 등)가 감지되면 `split`에서도 한쪽이 드롭돼 무음이 되지 않도록 **자동으로 양쪽 출력(L=1.0, R=1.0 · pan 0)** 으로 폴백하고, `#aiEarGuide` 배너(2초 자동 숨김)와 토스트로 `현재 기기 오디오가 모노(블루투스 통화 모드)라 좌우 분리 대신 양쪽으로 출력합니다 (유선 이어폰에서 좌우 분리 지원)`를 안내합니다. 모드 선택 시점에 이미 모노로 감지됐으면 선택 즉시, 아니면 첫 음성이 도착해 출력 `AudioContext`가 만들어지는 순간 안내합니다.
  - **`suspended` 보강** — `glPlayChunk()`·`rtApplyPan()`·출력 `AudioContext` 생성 시점에 `state === 'suspended'`면 `resume()`을 호출합니다.
  - 상태 확인용 `window.__interpreter.ai.state().earphone`에 `gMode` · `gMono` · `gDestCh` · `oaiMode` · `oaiMerge` · `oaiL` · `oaiR` · `oaiMono` · `oaiDestCh` · `monoOut` · `monoNoticed` · `guideText`를 추가했습니다.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`를 새 파이프라인에 맞게 갱신했습니다 — OpenAI·Gemini 기본 `ChannelMergerNode`(2) + 좌/우 Gain(`+1` → L=0·R=1, `-1` → L=1·R=0, `0` → L=1·R=1, 양쪽 동시 0 없음), `destination.channelCount = 2` 설정 확인, `ChannelMergerNode` 미지원 시 StereoPanner 폴백, 둘 다 없을 때 가운데 출력/<audio> 폴백, `maxChannelCount = 1` 모노 장치 모의에서 split 안전 폴백(L=1·R=1·pan 0)과 배너·토스트 문구·2초 자동 숨김, `suspended` → `glPlayChunk()`/`rtApplyPan()` 시 자동 `resume()`, 로컬·라이브 전수 PASS. 변경 부분 확인용 스크린샷은 `downloads/kr-en-interpreter/mobile_ai_earphone_mono_fallback_390x844.png`입니다.

## 🛠️ AI 직통 전체 점검 — 통역 방향 강화 · 턴 전환 좌우 정합성 · 에코 차단 · 채널 분리 discrete (2026-12-19)

안드로이드 실기기 실사용 보고("영어로 말하는데 영어로 통역하고, 이어폰 좌우도 되지 않음")에 따라 AI 직통 전체를 점검·수정했습니다.

- **① 통역 방향 지시문 강화(`rtInstructions` — OpenAI Realtime · Gemini Live 공용)** — 실시간 음성 모델이 입력 언어와 같은 언어로 대꾸·따라 읽기(영어 입력 → 영어 출력)를 막기 위해 `LANGUAGE DIRECTION — ABSOLUTE RULES` 절을 맨 앞에 추가했습니다. `INPUT IS KOREAN -> OUTPUT MUST BE ONLY {상대 언어}. NEVER output Korean.` / `INPUT IS {상대 언어} (OR ANY NON-KOREAN) -> OUTPUT MUST BE ONLY KOREAN (polite 해요체). NEVER output {상대 언어}.` / 같은 언어로 답·반복·에코·계속 금지(출력 언어는 항상 반대 언어) / 짧은 인사·추임새도 번역(`"Yes" -> "네"`, `"Okay" -> "알겠습니다"`, `"Hello" -> "안녕하세요"`, `"Thank you" -> "감사합니다"`, `"응" -> "Yeah"`, `"네" -> "Yes"`) / 입출력 예시 2쌍 / 자기 음성은 재번역 금지.
- **② 턴 전환 시 `panDir` 잔존 버그 수정** — 직전 턴 방향(예: 한국어→영어 `+1`)이 남아 다음 턴(영어→한국어)의 전사가 도착하기 전 초반 오디오가 반대 귀로 고정되거나 `private`(나만듣기)에서 무음으로 잘리던 문제입니다. `rtResetPanDir()`를 추가해 **OpenAI `response.created`** 와 **Gemini 새 응답의 첫 `modelTurn` 오디오**에서 방향을 다시 정합니다 — 이번 턴 입력 전사가 이미 왔으면 그 방향, 아직이면 `0`(양쪽 · 무음 아님 · `gain` 정상)으로 둡니다. `speech_started`마다 `RT.turnText`를 새로 모으고, 전사 완료가 AI 응답 자막보다 늦게 와도 자막 언어 기준 방향을 덮어쓰지 않습니다. 응답이 통역문 없이 끝나면 대기 말풍선의 `pending`을 풀어(`rtOnResponseDone`) 다음 턴 응답이 엉뚱한 말풍선에 붙지 않게 했습니다.
- **③ 자기 발화 에코 차단** — 스피커로 나간 AI 통역 음성이 마이크로 다시 들어와 같은 말을 재번역하는 루프를 막습니다. 방금(9초 내) AI가 읽은 통역문과 입력 전사가 **글자 2-gram Dice 유사도 0.72 이상 또는 6자 이상 통째 포함**일 때만 에코로 판정(`rtIsSelfEcho`) — OpenAI 는 `response.cancel`을 보내고 스트리밍·말풍선을 버리며, Gemini 는 해당 턴의 입력 전사·출력 자막·오디오를 모두 버립니다. 짧은 말("네", "Yes")이나 다른 문장은 에코로 보지 않으므로 실제 발화·인터럽트는 그대로입니다.
- **④ OpenAI Realtime `<audio muted=true>` 제거** — 안드로이드 크롬에서 `<audio muted=true>`이면 WebRTC 원격 오디오 디코딩·라우팅이 멈추는 사례가 있어 **`muted = false` · `volume = 0`** 으로 바꿨습니다(소리는 0, 요소는 살려 둠). 폴백 재생은 `volume = 앱 음량`.
- **⑤ 채널 분리 엄격화(`discrete`)** — `ChannelMergerNode(2)`·master `GainNode`·`destination`에 `channelInterpretation = 'discrete'`(master 는 `channelCount = 2`, `channelCountMode = 'explicit'`, destination 도 `channelCount = 2`), merger 는 `channelCountMode = 'explicit'`을 설정해 Web Audio `speakers` 믹싱으로 좌우가 섞이지 않게 했습니다(`ChannelMergerNode.channelCount`는 고정 1이라 건드리지 않음). `OfflineAudioContext` 재현 그래프에서 `L=0·R=0.135` / `L=0.135·R=0` / 양쪽 `0.135` 로 채널이 정확히 갈리는 것을 확인했습니다.
- **⑥ 안드로이드 블루투스 HFP 한계(남음)** — 블루투스 이어폰으로 마이크를 쓰면 OS가 통화 모드(모노)로 바꿔 기기·펌웨어에 따라 `maxChannelCount`가 여전히 `2`로 보고될 수 있습니다. 앱은 `maxChannelCount < 2`면 양쪽 출력으로 자동 폴백해 무음은 되지 않지만, **좌우 분리는 유선 이어폰에서만 확실히** 됩니다(실기기 확인 필요).
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`에 강화 지시문(OpenAI·Gemini 동일 함수), 턴 전환 `panDir` 초기화(OpenAI `response.created` · Gemini 첫 오디오 · `private` 무음 해제), discrete 채널 설정, `<audio> muted=false·volume=0`, 에코 감지·차단·정상 발화 유지·짧은 말 비차단 등 22개 체크를 추가했습니다(로컬·라이브 전수 PASS).

## 🔧 3모드 정리 · 실시간 번역 복원 · 오디오 라우팅 정리 (2026-12-19)

삼성 인터넷(Android) 실사용 보고 — "한쪽·양쪽 출력에서 말을 하면 번역을 안 하는 경우가 있고, 이어폰을 꽂아도 스피커로 나오고, 이어폰 좌우에서는 한국어를 하면 그대로 한국어를 한다" — 에 따라 앞선 2026-12-18~19 복잡한 추가분을 걷어 내고 **처음 잘 되던 구조로 복원**했습니다.

- **`🎧 나만듣기`(`private`) 완전 제거 → 3모드 UI** — 출력 모드 버튼을 `양쪽 출력`(`off`) | `한쪽 출력`(`oneway`) | `🎧 이어폰 좌우`(`split`) **3개 1행 3칸**으로 정리(`grid-template-columns: repeat(3, 1fr)`). `private` 관련 CSS(`[data-mode="private"]` 초록 테마)·HTML 버튼·JS 분기 전부 삭제. `rtBigDir()`는 `oneway`(-1)만, `rtOutputMuted()`는 `oneway`의 한국어 통역(`panDir === -1`)만, `rtBigListen()`은 한국어(`ko-KR`) 전용. 저장값에 `'private'`가 남아 있으면 `'off'`로 자동 이전합니다.
- **에코 차단 로직 전면 제거** — `rtIsSelfEcho`·`rtDiceBigram`·`rtNormSpeech`·`rtNoteAiText`·`rtCancelResponse`·`echoDrop`/`dropResp`/`lastReply`/`cancelLog` 삭제. 실제 발화를 에코로 오인해 말풍선·번역·응답을 씹어버리던 주범이었습니다. OpenAI `response.cancel`도 더 이상 보내지 않습니다.
- **`rtInstructions(pk)`를 초기 간결한 버전(`5fb83e9`)으로 복원** — 길던 절대 규칙·인사 예시 2쌍·중복 부정문·자기 음성 재번역 금지 문구를 빼고, 핵심 방향 한 줄(`Never speak in the same language as the input: Korean input -> speak ONLY {en}; {en} or non-Korean input -> speak ONLY Korean`)만 또렷하게 둡니다. 실시간 음성 모델이 한국어를 한국어로 따라 말하거나 무응답하던 문제를 줄입니다.
- **전사·말풍선 처리 단순화(중복 말풍선 수정)** — Gemini `glFlushUser()`는 이번 턴 사용자 말풍선(`gUserMsgId`)이 이미 있으면 새 말풍선을 만들지 않고 같은 말풍선 원문을 최신 전사로 맞춥니다. 응답 전사가 먼저 흐르는 중에 늦게 온 입력 전사 조각이 두 번째 말풍선을 만들거나 `pending`으로 남던 문제를 막습니다. `glOnServerContent`/`rtOnEvent`에서 에코 분기 제거.
- **출력 장치 강제 조작 제거(표준 오디오 그래프)** — `glOutCtx()`·`rtOaiRemoteAudio()`에서 `ac.destination.channelCount = 2` · `channelInterpretation = 'discrete'` · merger/master 의 `channelCountMode='explicit'`·`channelInterpretation='discrete'`·`channelCount` 강제 설정을 모두 걷어냈습니다. **ChannelMergerNode(2) + 좌/우 GainNode → master GainNode → destination**(폴백 StereoPannerNode, `maxChannelCount < 2` 모노 장치면 양쪽 출력 안전 폴백+안내)의 표준 그래프만 유지해 안드로이드·삼성 인터넷의 오디오 라우팅과의 충돌 가능성을 없앴습니다.
- **턴 전환 `rtResetPanDir`만 유지** — 새 응답 시작 시 직전 턴 `panDir`을 지우고 이번 턴 전사로 방향을 다시 정해(없으면 0) `oneway`의 초반 무음·잘림을 막습니다. 한쪽 출력의 큰 한글 자막·`🔊 크게 듣기`·출력 음량 슬라이더(0~100%, 기본 65%)는 유지.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`를 3모드·복원 구조에 맞게 갱신해 **로컬·라이브 전 항목 PASS**. 출력 모드 3버튼 1행 3칸(동일 폭·잘림 0·넘침 0), `private` 버튼 없음·저장값 이전, 복원된 지시문, 에코 차단 없음(같은 통역문이 입력으로 와도 정상 번역), Gemini 늦은 전사 조각의 중복 말풍선 방지, destination channelCount 설정 호출 0건(`speakers` 기본값), ChannelMerger/좌우 Gain/마스터 Gain/모노 폴백을 확인했습니다.

## 🎧 삼성 인터넷 무선 이어폰 출력 — Gemini 기본 샘플레이트·`<audio>` 브릿지 · OpenAI `<audio>` 직접 재생 (2026-12-19)

삼성 인터넷(Android) 실사용 보고 — "`1:1 대화`는 무선 이어폰으로 들리는데 `AI 직통`만 전혀 무선 이어폰으로 안 들리고 폰 스피커로 나온다" — 에 따라 크롬으로 옮기지 않고 삼성 인터넷에서 그대로 쓸 수 있게 AI 직통 출력 경로를 바꿨습니다.

- **① Gemini Live 출력 `AudioContext` — 기기 기본 샘플레이트**: `glOutCtx()`의 `new AC({ sampleRate: GL_OUT_RATE })`(24kHz 강제)를 **`new AC()`** 로 바꿔 안드로이드 블루투스 HFP(통화) 오디오 장치와의 샘플레이트 충돌을 없앴습니다. 24kHz PCM 재생은 `ac.createBuffer(1, n, GL_OUT_RATE)` 가 자동 리샘플링해 그대로 동작합니다(검증 환경 기본 44100Hz).
- **② Gemini Live 출력을 `<audio id="glAudioEl">` 브릿지로**: `master(gGain)` → `ac.createMediaStreamDestination()` → **`<audio id="glAudioEl" playsinline>`**(`srcObject = dest.stream` · `muted = false` · `volume = 1` · `play()`, 화면 밖 1px 투명 · `aria-hidden`) 로 내보내 OS가 `<audio>` 태그의 블루투스(미디어) 라우팅을 타게 했습니다. `createMediaStreamDestination`·`HTMLAudioElement` 가 없거나 연결·재생에 예외가 나면 즉시 `master.connect(ac.destination)` 으로 안전 폴백합니다. `rtTeardown()`·`rtResetSession()` 에서 `glAudioEl` 을 `pause()` · `srcObject = null` · DOM 제거로 정리합니다.
- **③ OpenAI Realtime — `off`/`oneway` 는 `<audio>` 직접 재생**: 양쪽 출력(`off`)·한쪽 출력(`oneway`)에서는 `AudioContext` 를 만들지 않고 **`RT.audioEl`(`<audio>`)로 직접 재생**합니다(`muted = false`, `volume = rtOutputMuted() ? 0 : aiVolumeGain()`). 브라우저 네이티브 WebRTC `<audio>` 출력이 블루투스 라우팅에 가장 확실합니다.
- **④ `split`(이어폰 좌우) 전환 때만 `AudioContext` 경로**: `이어폰 좌우`로 바꾸면 그때 `MediaStreamSource → ChannelMergerNode(2)+좌/우 Gain → master Gain → destination` 을 만들고 `<audio>.volume = 0` 으로 전환합니다. 다시 `off`/`oneway` 로 돌아오면 분리 노드를 끊고 `AudioContext` 를 닫아 `<audio>` 직접 재생으로 복귀합니다(`oaiSyncRoute()`, `oaiAcBuild()`, `oaiAcTearDown()`, `oaiDirectPlay()`). `split` 에서 좌우 분리 노드를 만들 수 없는 환경은 종전처럼 `<audio>` 안전 폴백(`oaiFallback`).
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 갱신: ① `glOutCtx` 가 옵션 없이 `new AudioContext()`(nargs 0 · 기본 44100Hz)로 만들어지는지, ② Gemini 출력 그래프가 `…→GainNode→MediaStreamAudioDestinationNode`(split 은 `…→ChannelMergerNode→GainNode→MediaStreamAudioDestinationNode`)이고 `<audio id="glAudioEl">`(muted=false·volume=1·srcObject 스트림·playsinline·DOM)로 연결되는지, `createMediaStreamDestination` 이 없는 환경에서 `…→GainNode→AudioDestinationNode` 로 폴백하고 `glAudioEl` 을 만들지 않는지, 세션 종료 시 `glAudioEl` 정리, ③ OpenAI `off`/`oneway` 에서 `AudioContext`·`oaiGain` 없이 `<audio>` 직접 재생(`volume` = 0.4225 / 무음 0 · 슬라이더 실시간 반영), ④ `split` 전환 시 `ChannelMergerNode` 경로 생성 + `<audio> volume 0`, `off`/`oneway` 복귀 시 해제·직접 재생 — **로컬·라이브 전 항목 PASS(241/241)**.

## 🔊 AI 직통 출력 모드 4가지 — 한쪽 한국어 · 한쪽 외국어 분리 + 이어폰 좌우 유지 (2026-12-19)

사용자 요청("이어폰 좌우 기능은 여전히 되지 않음. 한쪽출력 한국어, 한쪽출력 외국어로 나누어 주고 기능도 나누어줘") 뒤 정정("이어폰 좌우를 빼달라는게 아니었는데? 기능구현이 불가능한거야?")에 따라, **`🎧 이어폰 좌우`(`split`)는 그대로 두고** 한쪽 출력을 두 가지로 나눠 **출력 모드 4버튼(1행 4칸)** 으로 정리했습니다.

- **출력 모드 4버튼(1행 4칸 · 컬러 세그먼트, 390×844에서 잘림·넘침 0)**:
  - `양쪽 출력`(`off`, 인디고) — 한국어·외국어 통역 모두 소리로 (큰 자막 없음)
  - `한쪽 한국어`(`oneway_ko`, 에메랄드 그린) — **한국어 통역(`panDir -1`)만 소리로**, 외국어 통역(`panDir +1`)은 무음(`Gain 0` / `<audio> volume 0`) + 화면 하단 **큰 외국어 자막 카드**(`🔊 한쪽 한국어 · 외국어 자막`, 언어명 = 현재 상대 언어명, `🔊 크게 듣기` = 상대 언어 TTS)
  - `한쪽 외국어`(`oneway`, 보라) — **외국어 통역(`panDir +1`)만 소리로**, 한국어 통역(`panDir -1`)은 무음 + **큰 한글 자막 카드**(`🔊 한쪽 외국어 · 한글 자막`, 언어명 `한국어`, `🔊 크게 듣기` = `ko-KR` TTS)
  - `🎧 이어폰 좌우`(`split`, 청록) — 기존 그대로: `ChannelMergerNode(2)` + 좌/우 `GainNode` (+ `StereoPannerNode` 폴백 · 모노 장치 안전 폴백 · 모노 안내 배너)로 왼쪽(L)=한국어 통역 · 오른쪽(R)=외국어 통역
- **모드별 안내 배너(2초 자동 숨김)**: `🔊 한쪽 한국어 ON — 한국어 통역만 소리로 들리고, 외국어 통역은 소리 없이 큰 자막으로 보여 줍니다` / `🔊 한쪽 외국어 ON — 외국어 통역만 소리로 나가고, 한국어 통역은 소리 없이 큰 한글 자막으로 보여 줍니다` / 이어폰 좌우는 기존 문구 유지.
- **오디오 경로**: `off`·`oneway_ko`·`oneway` 는 직결(`GainNode → 출력` / `<audio>` 직접 재생)이고, `split` 일 때만 기존 `ChannelMergerNode(2)` 경로(OpenAI는 그때만 AudioContext 생성)를 탑니다. `rtOutputMuted()` 가 모드·방향별 무음 방향을 정하고, `rtBigDir()` 가 큰 자막 카드 방향을 정합니다(한쪽 한국어 `+1` / 한쪽 외국어 `-1`).
- **저장값 호환**: `oneway_ko`·`oneway`·`split` 그대로 유지, 예전 불리언 `aiEarphoneSplit=true` → `split` 으로 이전(저장), 없앤 `private`(나만듣기) → `off`.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 를 4모드 기준으로 갱신해 **로컬·라이브 전 항목 PASS** (4버튼 1행 4칸 · 4색 구분 · 한쪽 한국어/한쪽 외국어 무음·큰 자막·크게 듣기 TTS · split ChannelMerger 경로·모드 전환 재연결·모노 폴백·StereoPanner 폴백 · 저장값 이전).

## 🛠️ 통역 기능 전체 점검 — 문장 쪼개짐·자기 음성 역번역(에코) 차단 (2026-12-19)

사용자 피드백("인식이 이상해 한국어로 이야기 하니 한국어로 이야기하네. 통역 기능이 제대로 작동하게 전체 점검해줘" + 스크린샷: 한 문장 "와, 밥을 너무 왜 이렇게 많이 주는 거야?" 가 "Wow, why do they give" / "me so much food?" 두 말풍선으로 쪼개짐)으로 AI 직통(OpenAI Realtime · Gemini Live)의 인식·턴·지시문을 전면 점검했습니다.

- **① 문장 쪼개짐(VAD)**: OpenAI Realtime `server_vad` 의 `silence_duration_ms` 를 800 → **1150ms** 로 늘리고 **`interrupt_response: false`** 로 바꿔 말 사이 호흡·스피커 잔향에 응답이 끊기거나 다음 턴으로 쪼개지지 않게 했습니다(`create_response: true` 유지). Gemini Live `automaticActivityDetection` 도 **`silenceDurationMs: 1100`** · **`endOfSpeechSensitivity: 'END_SENSITIVITY_LOW'`**(말 끝 판단을 더 여유 있게)로 조정했습니다.
- **② 🔇 에코 게이트(자기 음성 되먹임 차단)**: AI 통역 음성이 스피커로 재생되는 동안 + 직후 잔향 **350ms** 동안 마이크 업링크를 잠급니다.
  - OpenAI WebRTC: `response.created` → 게이트 ON, 응답 델타마다 유지, `response.done` → 350ms 꼬리 후 자동 해제. 이 동안 마이크 트랙 `enabled=false` → 서버 VAD 가 AI 자기 목소리를 듣지 못합니다.
  - Gemini Live: 24kHz 재생 큐가 끝나는 시점 + 350ms 까지 게이트(마이크 트랙 `enabled=false` + `glMicStart` 의 PCM 전송 중단). `interrupted` 는 350ms 꼬리만 남기고 해제.
  - 무음 방향(한쪽 출력에서 소리를 막은 통역) 이거나 앱 음량이 0 이면 소리가 나가지 않으므로 게이트하지 않습니다.
  - **안전장치**: 한 번의 게이트는 최대 **15초**(`AI_ECHO_MAX_MS`)를 넘길 수 없고 `until` 타이머가 자동 해제합니다. `통역 종료` · 3분 무음 자동 종료 · 탭 이탈 · 오류 · 새 세션 시작(`rtTeardown`/`rtResetSession`) 시 반드시 해제되어 무한 뮤트에 빠지지 않습니다.
- **③ 지시문(`rtInstructions`) 정리**: 핵심 방향을 첫 규칙으로 두고 — *Korean input -> speak ONLY {en}; {en} or non-Korean input -> speak ONLY Korean* — "통역만 하고(잡담·창작·질문 대답 금지) 입력과 같은 언어로 절대 대꾸하지 않는다 · 1인칭 유지 · 질문은 해석만" 을 6개 규칙으로 구조화했습니다. 용어집은 SDC 핵심만 남겼습니다.
- **④ `temperature` 미전송**: GA Realtime 인터페이스에서 `temperature` 가 제거되어 보내면 `unknown_parameter`(400)로 세션 전체가 거부되므로 넣지 않습니다(역할 고정은 지시문으로).
- **⑤ 말풍선 중복 방어**: 같은 `item_id` 의 입력 전사 `completed` 가 두 번 와도 말풍선·통역은 하나만 만듭니다(`RT.doneItems`). 빈 전사·전사 실패는 말풍선을 만들지 않고, 오래된 자리표시자(원문 전사 미도착)가 새 발화 원문을 가로채지 않도록 정리했습니다.
- **⑥ 4가지 출력 모드·음량 바·2초 안내 배너·기존 UI 그대로 유지**.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 에 27)·27B)·28) 구간을 추가: VAD 설정·`interrupt_response:false`·`temperature` 없음·지시문/언어별 방향, OpenAI·Gemini 에코 게이트 ON/유지/꼬리/자동 해제/무음 방향 미게이트/안전 상한 15초/오류·종료 복구, 같은 `item_id` 중복·빈 전사 방어, 그리고 ⚙️ 설정(엔진 4종 연결 테스트 · 모델/목소리 선택 · 토글/속도/끝 판단 · 자막 설정 · 새로고침 유지 · 대화·설정 초기화) · 1:1 대화(Whisper→번역→TTS · 연속 대화 자동 전환 · 텍스트/재시도 · 확대/다시 듣기/복사/지우기) · 퀵문구(실행·추가·복원) · 도움말 · 실시간 자막(번역·듣기 TTS·전체 복사) — 로컬·라이브 전 항목 PASS.

## 📺 실시간 통역 모드 · 실시간 통역사처럼 짧게 끊어 통역 · 한국어 음성 늘어짐 수정 (2026-12-20)

사용자 피드백("계속 이어져서 이야기 하는것은 모두 듣고 통역을 하니 시간이 오래 걸림. 실시간 통역사 처럼 알아서 끊어서 통역해줘. 이어폰 좌우를 빼고 양쪽 통역 옆에 '실시간 통역' 기능을 넣어 cnn등의 뉴스를 자막으로 볼수 있도록 만들어줘. 양쪽 출력 등에서 한국어 번역시 목소리가 정상적으로 안나오고 늘어지는 경향이 있는데 수정해줘")로 3가지를 고쳤습니다.

- **① 출력 모드 4버튼: `양쪽 출력` | `📺 실시간 통역` | `한쪽 한국어` | `한쪽 외국어` (1행 4칸 · 390×844에서 잘림 0)**
  - `🎧 이어폰 좌우`(split) 버튼·`ChannelMergerNode` 좌우 분리 경로·모노 안내·안내 배너를 제거했습니다. 저장값 `split`/`private`/예전 `aiEarphoneSplit=true` 는 로드 시 `off`(양쪽 출력)로 안전 이전합니다.
  - **`📺 실시간 통역`(`live_sub`)**: CNN 뉴스·방송·긴 강연을 자막으로 보기 위한 모드입니다. **AI 음성을 완전히 재생하지 않아(무음)** 에코 게이트가 동작하지 않고 마이크를 잠그지 않고 계속 청취합니다. 번역 결과는 대화 카드 + 하단 **큰 자막 카드**(26px · 언어·`📺 실시간 통역 · 자막` 태그 · 크게 듣기 버튼 숨김)로 방향과 관계없이 즉시 표시됩니다. 선택 시 2초 안내 배너가 새 모드 문구로 표시됩니다.
- **② 실시간 통역사처럼 짧게 끊어 통역 (지연 최소화)**
  - 일반 모드(off·한쪽 출력): OpenAI `server_vad.silence_duration_ms` 1150 → **680ms**(650~700), Gemini Live `silenceDurationMs` 1100 → **600ms** + **`END_SENSITIVITY_HIGH`**.
  - `📺 실시간 통역`: OpenAI `silence_duration_ms` **450ms** · `interrupt_response: true`(소리 없음 → 에코 없음) · 말이 **4.5초** 넘게 이어지면 `input_audio_buffer.commit` + `response.create`로 강제 청크 분할.
    Gemini 는 세션 setup 에서 **`automaticActivityDetection.disabled: true`**(수동 VAD — 공식 스펙상 `activityStart`/`activityEnd` 는 자동 VAD 가 꺼져 있을 때만 허용) + **`activityHandling: NO_INTERRUPTION`**(강제 청크 응답이 다음 청크 활동에 끊기지 않게)으로 열고, 클라이언트 VAD 가 말소리 시작 시 `realtimeInput.activityStart`, **500ms 무음** 또는 **연속 발화 4.5초**마다 `realtimeInput.activityEnd`(+이어지면 `activityStart`)를 보내 턴을 끊습니다.
  - 모드 전환 시: OpenAI 는 `session.update`로 `turn_detection` 을 즉시 갱신하고, Gemini 는 SessionResumption 핸들로 같은 세션을 이어받아 새 VAD 설정으로 다시 연결합니다(핸들 없으면 현재 설정 유지).
- **③ 한국어 통역 목소리 늘어짐 수정 — `glPlayChunk` gapless 스케줄링**
  - 원인: 재생 큐가 비지 않았는데도 매 청크마다 `RT.gOutNext = now + 0.04` 로 밀어, 20~30ms PCM 청크 사이에 공백이 끼어 목소리가 늘어지고 부자연스러웠습니다.
  - 수정: **재생 큐가 비었을 때(첫 청크·끊긴 뒤)만 `now + 0.06`(60ms 지터 버퍼)**으로 시작하고, 이어지는 청크는 직전 끝 시각(`RT.gOutNext`)에 그대로 이어 붙입니다. 브릿지 `<audio id="glAudioEl">` 가 멈춰 있으면 재생 시점에 다시 `play()` 하고, Gemini 직결 경로(master GainNode → MediaStreamDestination → `<audio>`)는 그대로 유지합니다(안드로이드·삼성 인터넷 블루투스 라우팅).
  - `rtInstructions`: *Speak clearly at a natural, steady pace — never slow down or drag syllables.* 추가, 원문 복사·따라 말하기 금지 문구 보강.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 25구간(실시간 통역 24항목): 4버튼 순서·1행 4칸·안내 배너·색상, `split`/`private` 안전 이전, Gemini 수동 VAD `activityStart`/`activityEnd`/4.5초 강제 청크, OpenAI 450ms/4.5초 `commit`+`response.create`·`session.update`, 무음·에코 게이트 없음(마이크 안 잠금), 큰 자막 표시, **gapless 스케줄링(20ms 청크 3개 무간격·underrun 60ms)**, 390×844 콘솔 오류 0·가로 넘침 0 — **로컬·라이브 전 항목 PASS(332/332)**.

## 🏷️ AI 통역 탭 이름·순서 변경 (2026-12-20)

사용자 요청("AI 직통을 AI통역으로 이름을 바꾸고 좌측 첫번째로 하고 다음으로 1:1대화, 그리고 자막순으로 바꾸어줘")으로 상단 모드 탭을 정리했습니다.

- **탭 순서·이름** — `1:1 대화 | 🎬 자막 | 🎙️ AI 직통` → **`🎙️ AI 통역 | 1:1 대화 | 🎬 자막`** (아이콘 `🎙️`·`🎬` 유지, 390×844 한 줄 배치·가로 넘침 0).
- **문구 통일** — 앱 UI의 `AI 직통` 표기(탭·화면 안내·설정 섹션·도움말·토스트·오류 메시지·aria-label)를 모두 `AI 통역`으로 바꿨습니다(화면 코드 내 `직통` 문자열 0개).
- **호환성 유지** — 내부 `data-view="ai"`·`#tabAI`·`localStorage` 키는 그대로라 저장된 설정·모드가 이어집니다. (첫 화면은 당시 기존처럼 `1:1 대화`였고, 바로 아래 절에서 `🎙️ AI 통역`으로 바뀌었습니다.)
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`의 탭 검사를 새 순서(`tabAI` → `tabChat` → `tabSub`, 좌표 순서 포함)로 바꿔 로컬·라이브 전체 **332/332 PASS**.

## 🚀 첫 화면을 🎙️ AI 통역으로 변경 (2026-12-20)

사용자 요청("AI통역 앱이 바로 뜨도록 해줘")으로 앱을 열었을 때 보이는 기본 탭을 `1:1 대화` → **`🎙️ AI 통역`** 으로 바꿨습니다.

- **첫 화면** — 초기 HTML부터 `#tabAI` 활성(`on`·`aria-selected="true"`), `#viewAI` 표시(`.on`), `#viewChat`·`#viewSub` 숨김으로 시작하고, 초기화 코드의 `setView('chat')` 을 `setView('ai')` 로 바꿨습니다(로드 직후 깜빡임 없이 AI 통역 화면).
- **탭 전환·저장 동작** — 탭은 저장되지 않는 화면 상태(`state.view`)라 어느 탭을 골라도 그 탭이 바로 보이고, 다음에 앱을 다시 열면(새로고침·재실행) 저장된 설정·API 키는 그대로 이어진 채 첫 화면만 `🎙️ AI 통역`으로 열립니다. 기존에 저장된 `settings`·`localStorage` 값에는 손대지 않았습니다.
- **정리** — 알 수 없는 뷰 값의 기본 폴백과 자막 닫기 헬퍼(`subtitle.close`)도 기본 탭인 `ai` 로 맞췄습니다.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py`에 초기 로드 기본 탭 검증 4항목을 추가했습니다: ① 모바일 390×844 초기 로드 = `#viewAI` 표시·`#tabAI` 활성(나머지 탭 비활성) ② `#tabChat` 전환 시 1:1 대화 화면 정상 표시 ③ 데스크톱 1280×800 초기 로드 = AI 통역 ④ 설정·키를 저장한 뒤 새로고침해도 첫 화면 = AI 통역. 기존 1:1 대화 테스트는 먼저 `#tabChat`을 누르도록 조정 — 로컬 전체 **336/336 PASS**.
- **스크린샷** — `downloads/kr-en-interpreter/mobile_initial_ai_390x844.png`(초기 로드·키 없음) · `mobile_ai_reload_default_390x844.png`(설정 저장 후 새로고침).

## 🌐 언어 추가·관리 + AI 통역 TTS 설치 안내 제거 (2026-12-20)

사용자 요청("언어 추가 기능을 만둘어줘. Ai통역에 tts를 사용하지 않으면 tts 설치하라는 안내 나오지 않게 해줘")으로 상대 언어를 직접 추가·삭제할 수 있게 하고, TTS 음성 미설치 안내를 TTS를 실제로 쓸 때만 띄우게 정리했습니다.

- **어디서 추가하나** — ① 상단 **상대** 드롭다운 맨 아래 **➕ 언어 추가...** (고르면 드롭다운은 원래 언어로 돌아가고 언어 관리 시트가 열림) ② **⚙ 설정 → 🌐 상대 언어 → 🌐 언어 추가·관리**.
- **원클릭 인기 프리셋 20개** — 이탈리아어 `it` · 포르투갈어 `pt` · 러시아어 `ru` · 아랍어 `ar` · 인도네시아어 `id` · 몽골어 `mn` · 튀르키예어 `tr` · 힌디어 `hi` · 우즈베크어 `uz` · 카자흐어 `kk` · 말레이어 `ms` · 필리핀어 `tl` · 네덜란드어 `nl` · 폴란드어 `pl` · 스웨덴어 `sv` · 그리스어 `el` · 캄보디아어 `km` · 네팔어 `ne` · 미얀마어 `my` · 우크라이나어 `uk`. 탭하면 바로 추가되고 상대 언어로 선택됩니다.
- **직접 추가** — 언어 이름(한글/영문)만 적으면 `Intl.DisplayNames`와 내장 별칭으로 코드를 자동 매핑(예: `스와힐리어`→`sw`, `Arabic`→`ar`, `라틴어`→`la`)하고, 목록에 없는 언어는 선택 입력인 **언어 코드**(`it`, `sw`, `pt-BR` 등)로 추가합니다. 추가 언어는 코드별 메타(국기·BCP-47·MyMemory·Whisper language·문자권)를 자동으로 채웁니다.
- **전 영역 반영** — 추가 언어는 상대 드롭다운 · 1:1 대화 버튼·안내·방향 표시 · 🎬 자막 언어 칩(기본 10개 칩 뒤에 추가)·Whisper `language`·자막 자동 감지 매핑 · 🎙️ AI 통역 지시문(`rtInstructions`, OpenAI Realtime·Gemini Live)에 바로 적용됩니다.
- **삭제** — 시트의 **내가 추가한 언어** 목록에서 **🗑 삭제**로 언제든 뺄 수 있습니다(기본 제공 9개 언어는 삭제 불가). 사용 중이던 상대/자막 언어를 삭제하면 기본 영어(`en`)로 돌아갑니다.
- **저장** — 별도 키 `kim_sdc_custom_langs_v1`에 저장되어 새로고침·재실행 뒤에도 유지됩니다.
- **TTS 설치 안내 조건** — `이 기기에 ○○ 음성이 없습니다 … TTS에서 ○○ 음성을 설치하세요` 안내는 이제 **브라우저 TTS를 실제로 쓸 때만** 뜹니다. 🎙️ AI 통역 탭(AI가 직접 말함)에서는 언어를 바꿀 때·탭을 옮길 때·앱을 처음 열 때 모두 절대 뜨지 않고, 1:1 대화에서 번역음 자동 재생(TTS)이 꺼져 있거나 자막에서 🎧 듣기가 꺼져 있으면 뜨지 않습니다. 예약된 안내는 탭 전환·TTS 끄기 시 취소되고, 표시 직전에 조건을 다시 확인합니다.
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 29구간 추가: 프리셋 추가 · 이름만/이름+코드 직접 추가 · 새로고침 유지 · 전 영역 동작(자막 it|ko·1:1 ko|it 번역·AI 지시문) · 삭제 및 기본 영어 복귀 · AI 통역 탭/초기 로드/TTS 끈 상태에서 설치 안내 없음(대조군: 1:1 TTS 켜짐에서는 정상 표시) · 데스크톱 1280×800. 로컬·라이브 전체 **362/362 PASS**.
- **스크린샷** — `downloads/kr-en-interpreter/mobile_lang_modal_390x844.png` · `mobile_lang_added_ai_390x844.png` · `mobile_lang_sub_390x844.png` · `desktop_lang_modal_1280x800.png` · `desktop_lang_added_ai_1280x800.png`.

## 📱 AI 통역 화면 꺼짐 방지(Wake Lock) 보강 (2026-12-20)

`🎙️ AI 통역` 실행 중에도 화면이 꺼지지 않도록 AI 통역 전용 Wake Lock을 보강했습니다(영어 회화 앱의 화면 켜짐 유지 보강과 함께 진행).

- **AI 통역 전용 Wake Lock** — `🎬 자막` 모드의 `requestSubWake()` / `releaseSubWake()`(`SUB.wake`)와 별도로 **`requestAIWake()` / `releaseAIWake()`**(`RT.wake`)를 추가했습니다. `AI 통역` 세션의 활성 상태는 `RT.active`로 관리합니다.
- **세션 시작** — `🎙️ 통역 시작`(`rtConnect`, `RT.active = true`)에서 설정의 **`화면 꺼짐 방지`(`settings.keepAwake`) 값과 상관없이** `navigator.wakeLock.request('screen')`을 요청합니다. 이미 잠금이 살아 있으면 중복 요청하지 않고, 요청 직후 세션이 끝나면 늦게 도착한 잠금을 즉시 해제합니다.
- **세션 종료** — `⏹ 통역 종료` · 3분 무음 자동 종료 · 다른 탭 이동 · 앱 이탈(hidden) · 오류 · `pagehide` 등 세션이 끝나는 모든 경로(`rtTeardown`)에서 `release()`로 해제하고 `RT.active = false`로 되돌립니다.
- **백그라운드 복귀** — `visibilitychange`에서 `document.visibilityState === 'visible' && RT.active`이면 `requestAIWake()`를 다시 요청해 화면 꺼짐 방지를 유지합니다. (통역 중 앱을 벗어나면 기존처럼 유료 세션을 즉시 종료하므로 그때는 재요청하지 않습니다.)
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 30구간 추가: keepAwake OFF 상태에서 시작 시 `wakeLock.request('screen')` 1회 호출 · live 전환 뒤 유지 · `⏹ 통역 종료` 시 `release()` · connecting 중 hidden→visible 복귀 시 재요청 · live 중 잠금 자동 해제 뒤 visible 재요청 · live 중 hidden 시 세션 종료·해제(복귀 후 재요청 0) · 탭 이동 종료 시 해제 · 모바일 390×844 콘솔 오류 0·가로 넘침 0. 로컬·라이브 전체 **372/372 PASS**.
- **스크린샷** — `downloads/kr-en-interpreter/mobile_ai_wake_390x844.png`.

## 🏷️ AI 통역 출력 모드 4버튼 이름 변경 (2026-12-23)

AI 통역 화면의 출력 모드 4버튼 라벨을 더 직관적인 이름으로 바꿨습니다. 내부 모드 값(`off`·`live_sub`·`oneway_ko`·`oneway`)과 오디오 라우팅·VAD·에코 게이트·화면 꺼짐 방지 동작은 그대로입니다.

- **버튼 라벨** — `양쪽 출력` → **`대화 음성`** · `📺 실시간 통역` → **`무음 자막`** · `한쪽 한국어` → **`한국어만`** · `한쪽 외국어` → **`외국어만`** (390×844 한 줄 4칸·같은 폭·잘림 0 유지)
- **함께 바꾼 문구** — 버튼 `title`(툴팁·접근성), 모드 안내 배너(`무음 자막 ON …` · `🔊 한국어만 ON …` · `🔊 외국어만 ON …`), 모드 전환 토스트, 큰 자막 카드 태그(`무음 자막` · `🔊 한국어만 · 외국어 자막` · `🔊 외국어만 · 한글 자막`), Gemini 재연결 토스트(`무음 자막 · 수동 VAD`)
- **검증** — `qa/kr-en-interpreter-upgrade-test.py` 라벨 기대값을 새 이름으로 갱신해 로컬·라이브 전체 **372/372 PASS**
- **스크린샷** — `downloads/kr-en-interpreter/mobile_ai_modes_4buttons_390x844.png` · `mobile_ai_live_sub_gemini_390x844.png`.

## 호환성

- 저장 키(`kim_sdc_interpreter_v1`)와 퀵문구 키(`kim_sdc_quick_phrases_v1`), 사용자 추가 언어 키(`kim_sdc_custom_langs_v1`)는 그대로라, 예전에 저장한 설정·퀵문구가 그대로 이어집니다. 새 항목은 `partnerLang`(상대 언어, 기본 `en`), `talkAsr`(1:1 음성인식 방식, 기본 `auto`), `realtimeProvider`(`openai` 기본 / `gemini`), `realtimeModel`(`gpt-realtime-2.1`), `realtimeVoice`(`marin`), `geminiLiveModel`(`gemini-live-1`), `geminiLiveVoice`(`Kore`), `aiEarphoneMode`(`off` 기본 / `live_sub` / `oneway_ko` / `oneway` — 예전 `split`·`private` 는 `off` 로 이전), `aiVolume`(AI 직통 출력 음량 %, 기본 `65`)입니다.
- 예전 자막 언어 값(`en`/`ja`/`zh`/`ko`/`auto`)도 그대로 유효합니다.

## 사용

https://sogic8-web.github.io/kr-en-interpreter/

휴대폰 크롬에서 위 주소를 연 뒤 **홈 화면에 추가**하면 앱처럼 실행되며, HTTPS 주소이므로 마이크 권한을 바로 사용할 수 있습니다.
