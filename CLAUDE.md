# to-do-list — 데일리 업무 체크 (출근·퇴근 TO-DO / 일정 / 기록, Supabase 동기화)

## 작업 규칙 (Claude)
- 소유자에게 질문하지 말고 가장 합리적인 해석으로 바로 수정 → main에 커밋·푸시 → 변경 요약만 짧게 보고.
- 예외(먼저 확인): KV/D1/R2 데이터 삭제·스키마 파괴적 변경, 도메인·Worker 이름 변경, 시크릿 추가 필요, 비용 발생. 이 앱에서는 `WORKSPACE` 값·Supabase 프로젝트 변경, `DB` 구조 파괴적 변경(필드 이름 변경·삭제)도 먼저 확인 — 소유자의 실제 업무 기록이 들어 있음.
- 푸시 = 자동 배포. 문법 오류는 곧 서비스 장애이므로 푸시 전 반드시 검증(아래 "검증").
- 단일 파일 구조 유지. 프레임워크·빌드 도구·npm 의존성 추가 금지.
- 커밋 메시지는 한국어 한 줄.
- 스크립트는 ES5 스타일(`var`, `function`, 전역 `window.actXxx` 핸들러 + 인라인 `onclick`)로 작성돼 있음 — 같은 스타일 유지.
- 저장 로직(`loadAll`/`saveAll`/`LOADED` 가드)을 바꿀 때는 "서버를 못 읽은 상태에서 빈 DB 로 덮어쓰기" 가 절대 발생하지 않게 유지.

## 개요
- 지사장 개인 일일 업무 관리 PWA. 탭 5개: 플래너(`tab-plan`, 기본) / 출근(`tab-in`, 오늘 TO-DO·진행 현황) / 퇴근(`tab-out`, 오늘 업무 결과·완료 멘트·익일 TO-DO·오늘 메모) / 일정(`tab-sched`, 일정 등록·월 캘린더) / 기록(`tab-history`, 주간 요약·지난 기록·백업/이전).
- 기능: 우선순위(high/mid/low)·시간 지정, 완료 멘트(doneNote), 날짜 이동, 익일 이월(개별/전체), 반복 업무(매주 요일/매월 일자 자동 등록), 자연어 일정 파싱("9/24~27 충칭 출장"), 구글 캘린더 링크·ICS 내보내기(`업무일정.ics`), 주간 요약 복사, JSON 텍스트 내보내기/가져오기(병합).

## 배포
- 방식: GitHub Pages(main / root). 저장소가 private이면 꺼짐.
- URL/도메인: 미확인.
- 바인딩: 없음. 서비스워커 없음.
- 외부 서비스: Supabase `SUPA_URL=https://emoblnrvyqezitvymwbr.supabase.co`, `SUPA_KEY=sb_publishable_…`(공개키) — index.html 상수. `WORKSPACE`(데이터 행 id = 비밀 코드)는 2026-10-09부터 코드에 없음: 기기마다 처음 한 번 입력 → localStorage `todo.ws`.
- 시크릿: 없음. GitHub 저장소는 public(Pages 때문에 유지). 공개키는 vendor-directory와 같은 Supabase 프로젝트·같은 `workdata` 테이블을 씀.

## 파일 구조
- `index.html` — 전체 앱(CSS, HTML, `<script>` 204행~). `LOGO_WHITE` base64 로고.
- `manifest.json` — "데일리 업무 체크"/"업무체크", 테마 #1A2A4A.
- `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`.

## 아키텍처 / API
- 앱 로드: `loadAll()` → `GET {SUPA_URL}/rest/v1/workdata?id=eq.<WORKSPACE>&select=data`. 서버가 비어 있으면 `migrateFromClaude()`(Claude 아티팩트 `window.storage` 키 `wapp`)로 자동 이전.
- 저장: `saveAll()` → `POST /rest/v1/workdata` (Prefer: resolution=merge-duplicates) body `[{id:WORKSPACE, data:DB, updated_at}]`. 전체 DB 를 통째로 upsert.
- `LOADED=false`(서버 미확인) 상태에서 저장 요청 시 먼저 재로드·병합, 그래도 실패하면 저장 보류 + 배너.
- 요일별 순환 백업 `snapshotOnce()`: 세션당 1회 `id=<WORKSPACE>-bak-<0..6>` 행에 upsert(최근 7일 복구용).
- `configured()`: URL https, KEY 30자 초과, WORKSPACE 10자 이상일 때만 클라우드 사용. 코드가 없으면 `boot()`가 코드 입력 화면(`showWsGate`)을 띄움.
- localStorage: `todo.ws`(공간 코드) 하나만. 모든 요청에 헤더 `x-ws: <코드>`를 붙임 → Supabase RLS가 `id = x-ws` 또는 `id LIKE x-ws||'-bak-%'` 행만 허용(RLS 적용은 대시보드에서, 저장소에 SQL 없음).
- 공간 코드 관리(기록 탭): 입력 시 서버에 그 id가 있어야 통과(없는 코드로 빈 공간 생성 방지). '새 코드로 바꾸기' = 새 id에 DB 저장·확인 → 옛 행은 데이터 유지 + `movedAt` 표시(옛 코드를 기억한 기기는 코드 입력 화면으로) → 새 코드 표시. '이 기기에서 잊기'.
- 렌더: `render()` 가 `S.mode` 에 따라 `#view` innerHTML 재생성.

## 데이터
- Supabase 테이블 `workdata(id text PK, data jsonb, updated_at)`. 생성 SQL 은 저장소에 없음.
- `DB = {days:{"YYYY-MM-DD":{todos:[…], note:""}}, sched:[{id,title,start,end}], recur:[{id,text,priority,type:'w'|'m',n}], recurSeed:{"<recurId>:<date>":1}}`.
- todo: `{id, text, priority:'high'|'mid'|'low', done, time?:"HH:MM", doneNote?, recur?:true, src?:'brief'}`. `src:'brief'`는 요약 붙여넣기로 추가된 항목. 정렬 `ORDER={high:0,mid:1,low:2}` 후 시간순.
- 반복 업무 `seedRecur()`: 오늘·내일 날짜에 매칭되면 1회만 TO-DO 추가(`recurSeed` 로 중복 방지). `type:'w'` 는 `n`=요일(0=일), `'m'` 은 `n`=일자.
- 가져오기 병합 규칙: 없는 날짜 추가, 있는 날짜는 text 중복 아닌 todo 만 추가, note 는 비었을 때만, sched 는 title+start+end 중복 제외.
- 세션 상태 `S = {mode:'in'|'out'|'sched'|'history', tKey, tmKey, today, tomorrow, sched, index, viewDay, weekOff, calY, calM, moveFor, timeFor, noteFor, …}`.

## 요약 붙여넣기 (2026-10-08)
- 출근 탭 "메일·위챗 요약 붙여넣기" 카드: 아침 메일 업무표(🔴→high, 🟡→mid, ⚪·제외 무시)나 기업위챗 요약(①③→high, ②→mid, ④ 무시)을 붙여넣으면 `parseBrief()`가 후보를 만들고, 체크한 항목만 오늘 TO-DO에 추가. 앞에 [메일]/[위챗] 표시, 이미 있는 항목(앞 40자 공백 제거 비교)은 기본 해제.
- 메일 업무표는 별도 예약 작업이 사용자 PC의 Outlook 내보내기 파일로 매일 06:50에 만든다(이 저장소 밖).

## 📲 네이버 캘린더 자동 동기화 (2026-10-19)
- 일정 탭 카드 `subscribeCardHTML()`: 상태 줄(`#nsync`, `/todo/status`) + 지금 동기화 / 전부 다시 올리기(`force`) / 아이폰 직접 구독(선택, `webcal://voice.zhnote.net/todo/ics?k=`). `saveAll()` 성공마다 `scheduleNaverSync()`(2.5초 디바운스) → `POST https://voice.zhnote.net/todo/sync {k}`(남은 건이 있으면 최대 6번 반복).
- 서버는 sz-chinese 저장소 `voice/todo.js`(sz-voice Worker): Supabase 를 같은 공개키 + `x-ws` 로 읽어 네이버 CalDAV 캘린더 **"업무 일정"**(시크릿 `NAVER_CAL` 로 변경)에 PUT/DELETE. 일정 = 종일·기간, 시각 있는 TO-DO = 30분 블록(±60일, 완료 ✓). UID `<sched.id>@eland-dailywork` / `todo-<id>@eland-dailywork` 만 관리(다른 네이버 일정 안 건드림). 크론 15분 보정. 앱 → 네이버 한 방향(네이버에서 고친 건 앱으로 안 옴).
- 배경: 예전 '전체 캘린더 등록(.ics)' 파일을 네이버에 넣은 'TO-DO LIST' 캘린더가 한 번 복사라 삭제·추가가 안 따라옴(소유자는 네이버 위젯을 계속 쓰고 싶어 함). 파일 버튼은 '파일로 받기'로 유지.

## Claude 일정 붙여넣기 (2026-10-27)
- 일정 탭 카드 `claudeCardHTML()`: Claude가 대화에서 정리해 준 줄 단위 일정을 붙여넣으면 `parseClaudeSched()` → 미리보기(체크) → `actClAdd()`.
- 한 줄 형식: `날짜 [시간[-종료]] 제목 [@장소] [!]`. 날짜 `2026-10-28` / `10/28` / `10.28`(요일 괄호 허용), 기간 `10/31~11/4`. 끝의 `!` = 높음.
- 시간 있고 하루짜리 → 그날 `DB.days[날짜].todos`에 `{time, src:'claude'}` TO-DO(종료 시각은 텍스트에 `(~HH:MM)`). 시간 없거나 기간 → `DB.sched`.
- 중복(같은 날 같은 시간·같은 텍스트 / 같은 title+start+end)은 기본 해제. 저장은 `setDay`로 오늘·내일을 먼저 DB에 반영한 뒤 한 번의 `saveAll()`.
- 시간 있는 TO-DO(내일 이후 날짜 포함)는 일정 탭 캘린더 점·'N월 일정' 목록에도 표시(`timedTodosIn`, 네이비 막대 + 'TO-DO' 표시, × = `actDelTimed`). 2026-10-30: 예전엔 오늘·내일 외 날짜의 시간 TO-DO가 화면 어디에도 안 보여 '반영 안 됨'으로 오해됨.
- Claude는 공간 코드를 모른다. 2026-12-11부터는 붙여넣기 외에 Claude 대기열 경로가 있음(아래).

## 🤖 Claude 대기열 자동 반영 (2026-12-11)
- 소유자 '대화에서 나온 일정을 붙여넣지 않아도 자동으로'. Claude(Duet)가 Cloudflare 커넥터로 D1 `todo-agent` 의 `ops` 표에 추가/수정/삭제를 넣으면 sz-chinese `voice/todo.js` `todoAgentRun`(크론 15분 + 앱 저장 직후 `/todo/sync`)이 이 DB 에 반영하고 이어서 네이버 동기화. 서버는 KV `todo:ws` 의 공간 코드로 Supabase 에 씀(토큰·시크릿 없음). 상세는 sz-chinese CLAUDE.md.
- 서버가 쓰는 필드(추가만, 파괴적 변경 없음): `DB.agSeq`(반영 번호), 바뀐 항목 `ag`(그 번호), 추가 항목 `src:'agent'`, `DB.agDel [{id,v,at}]`(지운 기록 200개), `DB.agAt`. 매일 첫 반영 전 `<코드>-bak-agent` 행에 통째 백업.
- 앱 `mergeAgent()`(saveAll 직전): `select=s:data->agSeq` 로 번호만 확인 → `AG_SEEN`(읽은 번호)보다 크면 서버 DB 를 받아 `agMerge` 로 그 번호보다 새 항목·삭제만 내 DB 에 합친 뒤 저장. 그 밖의 다른 기기 동시 편집은 예전처럼 last write wins.

## 플래너 탭 (2026-11-16)
- 첫 탭·기본 화면 `tab-plan`(`plannerHTML()`), AKIVO 4X 플래너 형태. 화면이 넓으면 `body.wide`(최대 1120px) 2단.
- 상단: 날짜·요일·‹ 오늘 › 이동(`S.pKey`), 요약(달성률 링 = 시간표 칸+TO-DO 완료/전체, 집중 SET 수 = 연속 '집중' 묶음, 분류별 완료 시간).
- 시간표 05~23시: SET / TIME / 분류 / ACTION(실제, 비우면 PLAN을 흐리게) / 우선순위 / ✓ / PLAN. 줄 누르면 편집(분류 칩·계획·실제·우선순위·몇 시간 연속). 같은 내용 연속 칸은 합쳐 보임. 시간 있는 TO-DO는 해당 시각 줄에 표시.
- 분류 `PL_CATS`: focus 집중 / work 업무 / comm 소통 / field 현장 / life 생활.
- 오른쪽: TO-DO(시간 없는 것) / HABITS(`DB.habits` 편집 가능, 날짜별 `day.hb`) / NOTE(KEYWORD `day.kw`, IDEA `day.idea`, ETC = 기존 `day.note` 공유).
- 데이터는 추가 필드만: `day.plan={"07":{c,p,a,pr,d}}`, `day.hb`, `day.kw`, `day.idea`, `DB.habits`. 기록 없는 날은 `S.plTmp` 임시 객체 → 저장 시에만 DB 반영. JSON 가져오기 병합은 이 필드들을 합치지 않음(없는 날짜만 통째로 추가).
- '전날 계획 불러오기' = 전날 분류·계획을 빈 칸에만 복사(체크 해제 상태).

## 도메인 규칙
- 하루 흐름: 출근 시 오늘 TO-DO 확인 → 퇴근 시 결과 체크·완료 멘트·익일 TO-DO 작성·미완료 이월.
- 날짜 키는 로컬 시간 `YYYY-MM-DD`(fmtKey). 요일 표기 `WD=["일","월",…,"토"]`.
- 구글 종일 일정 종료일은 배타(+1일). 자연어 날짜 파서는 연도 생략 시 올해, 범위 `~`, `-`, `–` 지원.

## UI 규칙
- E·LAND CI: `--red:#D51030`, `--navy:#1A2A4A`, `--grey:#969BA5`, `--hair:#E1E4EA`, `--bg:#F6F7F9`. 네이비 헤더 + 흰 로고 + 레드 라인, 카드형 섹션(`.card`, 강조 헤더 `.card-h.accent`).
- 폰트 Noto Sans KR / Malgun Gothic / Apple SD Gothic Neo, 본문 15px, 최대폭 720px.
- 한국어 UI. 푸터 "E·LAND GUANGZHOU · 宇旭贸易（上海）有限公司 广州深圳分公司".

## 주의사항 / 알려진 이슈
- 2026-10-09: RLS 없이 공개키만으로 `workdata` 전체 조회 가능했던 것을 확인 → 같은 날 RLS 적용(정책 `ws_only` = 헤더 x-ws와 같은 id 또는 id-bak-%, `vendors_public` = vendor-directory 행만 예외). 공개키만으로 목록을 조회하면 vendors 행 1개만 보임.
- 배포: GitHub Pages(저장소 public 필요 — 무료 계정은 private 전환 시 Pages가 꺼져 404). 2026-10-09 비공개→공개로 되돌림. 코드에 공간 코드가 없으므로 공개여도 무방.
- 저장이 전체 DB 통째 upsert(last write wins) — 두 기기 동시 편집 시 한쪽 변경 유실 가능.
- 서비스워커 없음 → 오프라인에서 새로 열 수 없음. 서버 미연결 시 입력은 세션 동안만 유지.
- 중국 본토에서 `*.supabase.co` 접속 가능 여부 미확인.

## 검증
```bash
# 저장소 루트에서 실행
node -e "const h=require('fs').readFileSync('index.html','utf8');let i=0;for(const m of h.matchAll(/<script(?![^>]*src=)[^>]*>([\s\S]*?)<\/script>/g)){i++;new (require('vm').Script)(m[1])}console.log('script OK',i)"
node -e "JSON.parse(require('fs').readFileSync('manifest.json','utf8'));console.log('manifest OK')"
# 인라인 onclick 이 참조하는 act* 함수가 모두 정의돼 있는지
node -e "const h=require('fs').readFileSync('index.html','utf8');const def=new Set([...h.matchAll(/window\.(act\w+)\s*=/g)].map(m=>m[1]));const used=new Set([...h.matchAll(/\b(act[A-Z]\w*)\(/g)].map(m=>m[1]));const miss=[...used].filter(x=>!def.has(x));console.log(miss.length?'MISSING '+miss:'handlers OK')"
```
