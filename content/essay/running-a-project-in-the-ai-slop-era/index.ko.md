---
title: "AI 슬롭을 방지하는 법, 프로젝트 저장소 운영 방법"
date: 2026-12-01T01:25:00+09:00
tags: ["오픈소스", "github", "ai", "에이전트", "기여 규칙", "u-boot", "t2 sde", "프로젝트 운영"]
cover: "img/cover.jpg"
toc: true
---

슬롭을 받는 쪽의 이야기를 하기 전에, 내가 보내는 쪽에서 한 실수부터 적는다. 그다음에 AI 가 쓴 코드를 믿고 내보내려면 무엇이 필요한가를 다룬 강연, 실제 프로젝트 세 곳이 AI 와 외부 기여를 다루는 방식을 적고, 마지막으로, 만약 AI 에이전트와 사람이 함께 참여하는 프로젝트를 운영한다면 어떤 식으로 구성해야 하는지를 정리한다.

## 먼저, 내가 U-Boot 에 메일을 보내며 한 실수

U-Boot 는 임베디드 기기에서 하드웨어를 초기화하고 운영체제 커널을 부팅하는 오픈소스 부트로더다. 개발은 메일링 리스트에서 이뤄진다.

![U-Boot 로고와 개요 표. 개발 DENX Software Engineering, 첫 릴리스 1999년 10월 15일, 라이선스 GPL-2.0-or-later](img/u-boot-wikipedia.png "Das U-Boot. 출처: Wikipedia, en.wikipedia.org/wiki/Das_U-Boot. 로고는 CC BY-SA 4.0")

2026년 11월 26일과 27일에 U-Boot 담당자들에게 버그 보고 세 건을 보냈다. AI 로 후보를 찾고 sandbox 빌드에서 재현한 것들이었다. 세 건 모두 같은 답을 받았다. 문서를 먼저 보라는 것, AI 사용은 권하지 않는다는 것, 문제가 실제이고 마주칠 수 있는 것인지는 사람이 확인해야 한다는 것.

### 무엇을 틀렸나

| 한 일 | U-Boot 문서에 적힌 것 |
|---|---|
| 담당자에게 개인 메일로 먼저 보냈다 | `doc/develop/security.rst`: 첫 연락처는 공개 메일링 리스트다. 담당자와 Tom Rini 를 함께 넣는다. 프로젝트는 비밀유지계약을 맺을 수 없다 |
| 패치를 첨부 파일로 붙였다 | `sending_patches.rst`: 첨부 없이 일반 텍스트로만 보낸다. `b4` 나 `git send-email` 을 쓴다 |
| 세 건을 이틀 사이에 보냈다 | `process.rst`: 덜 익은 패치를 서둘러 보내 여러 사람의 검토 노력을 낭비하는 것보다 하루 더 테스트하고 늦게 보내는 편이 낫다 |
| 보내기 전에 리스트를 검색하지 않았다 | 문서에 따로 적힌 규칙은 아니다. 그러나 결과가 아래와 같았다 |

보낸 뒤에야 리스트를 검색했다.

- EFI PE 로더 건은 이미 3주 전에 다른 사람이 올린 시리즈(v3, 11개 패치)가 다루고 있었다.
- btrfs 건은 8월에 다른 사람이 공개로 보고한 것과 같았다.
- 보내려고 준비해 둔 GPT 관련 두 건도 이미 리스트에 올라온 패치와 겹쳤다.
- 선행 보고를 찾지 못한 것은 한 건뿐이었다.

문서 밖의 실수도 있다.

- 리눅스 커널의 절차를 그대로 옮겼다. 커널은 보안 문제를 비공개 주소로 먼저 받는다. U-Boot 는 그렇지 않다. 절차를 AI 에게 물었고, 그 답을 U-Boot 문서와 대조하지 않았다.
- 크래시가 재현된다는 것만으로 제목에 보안 문제라고 적었다. 공격자가 어디서 시작해 무엇을 넘는지를 먼저 채우지 않았다.
- 재현은 전부 sandbox 빌드에서 한 것이었다. 실제 보드에서는 확인하지 않았다.
- 한 건은 담당자의 답을 받기 전에 CVE 번호부터 신청했다. U-Boot 는 CVE 를 배정하지도 요구하지도 않고, 절차를 복잡하게 하고 처리를 늦출 수 있다고 적어 두었다.

### EFI PE 로더 건이 어떤 것이었나

세 건 가운데 기존 시리즈와 겹친 EFI PE 로더 건을 그림으로 적어 둔다. 그 시리즈의 제목이 efi_loader: check PE images before using them 이다.

U-Boot 는 UEFI 역할을 할 수 있다. 그때 EFI 부트로더 같은 `.efi` 파일을 읽어 메모리에 올리는 코드가 EFI 로더다.

![UEFI Boot. UEFI, EFI Boot Loader, Kernel, Operating System 순서의 상자 네 개](img/uefi-boot-process.png "UEFI 부팅 순서. 첫 상자가 둘째 상자의 파일을 읽어 실행한다. 그림: Amila Ruwan 20, CC BY-SA 4.0, Wikimedia Commons")

`.efi` 파일은 PE 형식이다. 헤더에 크기와 위치를 나타내는 숫자가 줄지어 있고, 로더는 그 숫자를 보고 메모리를 잡고 복사한다. 이 숫자는 파일을 만든 쪽이 적는 값이다.

![PE 파일 구조. DOS 헤더, COFF 헤더, Optional 헤더, 데이터 디렉터리, 섹션 헤더가 색으로 나뉘어 있다](img/pe-structure.png "32비트 PE 파일의 구조. 연두색 영역에 SizeOfOptionalHeader 와 NumberOfSections 가, 맨 아래 자홍색 영역에 섹션의 VirtualAddress 와 VirtualSize 가 있다. 그림: ByteBiter, CC BY 4.0, Wikimedia Commons")

내가 만든 이미지는 두 가지였다.

하나는 헤더 복사다. 로더는 섹션 헤더의 값으로 버퍼 크기를 정하고, 헤더를 복사할 길이는 COFF 헤더의 값으로 계산했다. 두 값을 서로 견주지 않았다. 버퍼는 작게, 헤더는 크게 적은 파일을 주면 버퍼 밖으로 복사된다.

![버퍼 A 에 넘치게 쓰면 옆의 B 가 덮어써지는 그림](img/buffer-overflow.png "버퍼 넘침. 8칸짜리 A 에 9글자를 쓰면 옆의 B 가 바뀐다. 그림: Wikimedia Commons, CC BY-SA 2.0")

다른 하나는 섹션의 주소와 크기를 더하는 자리다. 둘 다 32비트 값이어서, 합이 범위를 넘으면 작은 수로 돌아온다. 그러면 주소에 크기를 더한 값이 한도 안인지 보는 검사를 통과한다.

![3비트 수를 원 위에 놓은 그림. 111 다음이 000 이다](img/integer-wrap.png "정수 넘침. 3비트에서는 111 다음이 000 이다. 32비트도 같은 원이다. 그림: wieschoo.com, CC BY-SA 3.0, Wikimedia Commons")

시큐어 부팅을 켠 sandbox 빌드에서 서명 없는 정상 앱은 거부됐고, 조작한 두 이미지는 인증되지 않았다는 메시지 뒤에 죽었다. 기존 시리즈를 적용한 뒤에는 둘 다 메시지와 함께 거부됐다.

```
header copy:   efi_image_parse: Invalid PE headers
section wrap:  Section 1 virtual address overflow
```

두 지점을 처음 짚은 것은 AI 였다. 내가 한 것은 그 후보로 이미지를 만들고, 시큐어 부팅 환경을 꾸려 재현하고, gdb 로 넘친 바이트가 파일 내용과 같은지 확인하고, 수정을 시험한 부분이다. 코드 실행까지 되는지는 확인하지 않았다.

### 그 뒤

세 스레드에 정정과 사과를 보냈다. EFI 로더 담당자가 기존 시리즈로 내 이미지가 막히는지 확인해 달라고 했다. 시리즈를 main 위에 적용해 sandbox 에서 돌렸고, 조작한 이미지 둘 다 거부되고 서명된 정상 앱은 그대로 실행되는 것을 확인해 답했다. 내 패치는 필요 없었다. 담당자는 보고가 문제가 실제임을 보이는 데 도움이 됐다고 했고, 시리즈를 넣을 때 보고자로 이름을 적어도 되겠느냐고 물었다.

결과적으로 쓸모가 있었던 것은 패치가 아니라 재현 이미지와, 남의 수정이 그것을 막는다는 확인이었다.

### 고칠 것

1. 제출 이야기가 나오면 먼저 그 프로젝트의 문서를 읽는다. U-Boot 는 `security.rst`, `sending_patches.rst`, `process.rst` 다. 다른 프로젝트의 관행을 옮기지 않는다.
2. 보내기 전에 메일링 리스트를 검색한다. 같은 파일, 같은 함수 이름으로.
3. 공개 리스트로 보낸다. `scripts/get_maintainer.pl` 이 알려 주는 담당자를 넣는다.
4. 패치는 `git send-email` 이나 `b4` 로 본문에 넣어 보낸다. 보내기 전에 빌드, 테스트, `checkpatch` 를 돌린다.
5. 한 번에 한 건만 보낸다. 답을 본 뒤에 다음 것을 보낸다.
6. 공격 모델을 채우지 못한 것은 보안 문제라고 부르지 않고 일반 버그 수정으로 보낸다.
7. 직접 돌려 본 것과 코드로만 읽은 것을 구분해 적는다. sandbox 에서만 했으면 그렇게 적는다.
8. CVE 는 패치가 리스트에 올라간 뒤에 그 링크를 근거로 신청한다.
9. AI 를 썼으면 밝힌다. 질문이 오면 답하는 사람은 나다.

이 아홉 가지는 전부 글로 쓴 다짐이다. 아래 강연의 말로 하면 가장 약한 층에 있다. 그래서 몇 가지는 스크립트로 옮기려 한다. 발송 스크립트가 리스트 검색 기록이 없으면 멈추고, `checkpatch` 가 통과하지 않으면 멈추고, 받는 사람 목록을 `get_maintainer.pl` 출력과 대조하고, 실제로 보내기 전에 받는 사람을 화면에 보여 주게 하는 것이다.

내가 받는 쪽이었다면 이 세 통은 슬롭으로 보였을 것이다. 문서를 읽지 않았고, 이미 있는 것을 찾아보지 않았고, 한꺼번에 왔다. 아래에 적는 것은 그 반대편에서 본 이야기다.

## 강연: All Code Is Slop (Except Mine)

Lauren Tan 의 강연이다. 2026년 11월 14일에 AI Engineer 에 올라왔고 17분 31초다. 영상을 직접 받아 적은 것이 아니라 행사 쪽이 올린 정리 글을 읽었다.

![강연 영상의 첫 화면. 슬라이드에 all code is slop, 아래에 발표자 이름과 소속](img/talk-title.jpg "강연 영상 0:26. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit, youtube.com/watch?v=O_zcc6Xl12g")

슬라이드는 영상에서 해당 시각의 화면을 뽑은 것이다.

제목은 농담이다. 남의 코드를 슬롭이라 부르기는 쉽고, 어려운 것은 자기가 낸 3,000번째 풀 리퀘스트라는 뜻이다. 강연자는 한 달에 풀 리퀘스트 3,000개를 운영 환경에 내보냈고 그중 다수는 자는 동안 올라갔다. 그 속도에 익숙해지는 데 여섯 달이 걸렸다고 한다. 에이전트가 사람이 읽는 속도보다 빨리 쓰게 되면, 문제는 어떻게 다 읽느냐가 아니라 읽지 않고도 품질을 어떻게 지키느냐로 바뀐다.

![월별 풀 리퀘스트 수 막대 그래프. 3월 68개에서 10월 3,127개까지](img/talk-3000-prs.jpg "i shipped 3,000 PRs to prod last month. 3월 68개에서 10월 3,127개까지 늘었다. 영상 0:47. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

### 뒤집힌 신뢰 피라미드

엔지니어링 시간을 어디에 쓸지를 넓은 층부터 좁은 층 순으로 놓은 그림이다.

![거꾸로 선 삼각형. 위에서부터 codebase, static analysis, verification, prose, human review. 왼쪽에 아래로 향하는 cost 화살표](img/talk-pyramid.jpg "the poteto pyramid. 아래로 갈수록 비용이 크다. prose 층에 rules, skills, AGENTS.md 가 적혀 있다. 영상 15:13. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

| 층 | 내용 | 성격 |
|---|---|---|
| 1 | 코드 구조와 API | 한 번 코드로 정하면 계속 적용된다. 문제가 되는 선택지를 아예 없앨 수 있다 |
| 2 | 린트, 타입 검사, 컴파일러, 테스트 | 코드가 아직 허용하는 실수를 잡는다 |
| 3 | 실행 검증, 형식 검증 | 중요한 성질이 성립하는지, 동작이 요청과 맞는지 확인한다 |
| 4 | 글로 쓴 규칙 | 가장 작은 층. 판단이 필요한 결정에만 쓴다 |
| 5 | 사람의 리뷰 | 피라미드의 끝. 비용이 가장 크다 |

리뷰에서 같은 지적이 반복되면 고칠 곳은 둘 중 하나라고 한다. 그 실수를 쓰기 어렵게 API 를 바꾸거나, 그것을 잡아내고 무엇을 고칠지 알려 주는 검사를 넣거나.

### 저장소가 에이전트의 본보기다

에이전트가 보는 가장 큰 입력 가운데 하나가 저장소 자체다. 임시방편 하나를 남겨 두면 다음 에이전트가 그것을 관례로 받아들인다. 강연자는 이것을 정원 가꾸기에 견준다.

사례로 타이머가 나온다. 에이전트가 타이밍 문제를 타이머로 때웠고, 옆에 그 타이머가 왜 정당한지 설명하는 주석을 달았다. 그런 예가 쌓이자 타이머가 관례처럼 보였다. 앱 전체로는 타이머를 빠르게 만들고 없애는 일이 가비지 컬렉션을 일으켜 사용자가 끊김을 느꼈다.

그래서 그 팀은 주석의 99%를 금지했다. 주석은 낡고, 사람은 건너뛰고, 잘 쓴 경고도 다음 변경을 막지 못한다는 이유다. 지침은 린트 진단 메시지에 넣었다. 에이전트가 규칙을 어기는 바로 그때 메시지를 만난다.

![dune: a framework for agents. app framework 에 one folder per feature, strict import bans, no comments in code 를 더한 그림](img/talk-dune.jpg "구조로 정한 세 가지. 기능마다 폴더 하나, 엄격한 import 금지, 코드에 주석 없음. 영상 5:03. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

![stop agents from writing unsolicited markdown](img/talk-markdown.jpg "시키지 않은 마크다운을 에이전트가 쓰지 못하게 한다. 영상 7:04. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

### 검증에 드는 비용

에이전트가 앱을 직접 실행해 기능을 써 보게 한다. 기능 지도(feature map)는 사용자 관점에서 기능을 나열한 목록으로, 요청하는 사람과 에이전트가 같은 말을 쓰게 해 준다. 다른 엔지니어의 사례로, 하루 토큰의 70%를 검증에 쓰고 20~30%를 작성에 쓴다는 숫자가 나온다.

![runtime verification. 왼쪽에 feature map, 오른쪽에 CLI 명령, 아래에 agent checks its own work](img/talk-runtime-verification.jpg "실행 검증. 기능 지도는 어떤 기능이 있고 사용자가 어떻게 닿으며 무엇이 동작을 증명하는지를 잇는다. CLI 로 실제 앱을 조작하고 스크린샷을 남긴다. 영상 10:41. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

슬라이드 아래에 적힌 주소가 강연자의 플러그인 저장소다. README 에 이렇게 적혀 있다.

> there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.

![cursor/plugins 저장소의 pstack 폴더와 README](img/pstack-repo.png "pstack. 2026년 12월 1일에 본 화면. 출처: github.com/cursor/plugins/tree/main/pstack")

### 순서

전부 자동화하려는 팀에게 주는 순서가 있다.

1. 에이전트가 실수를 반복하면, 새로 생기는 것을 막는 린트 규칙부터 만든다.
2. 다음 에이전트가 베낄 수 있는 옛 예를 치운다.
3. 에이전트가 결과 동작을 확인할 방법을 준다.
4. 이 안쪽 고리가 돈 뒤에 대량 자동화로 간다. 고쳐 쓰고 확인하는 고리가 계속 틀린 변경을 낸다면, 복사본을 늘릴수록 고치는 데 드는 토큰도 늘어난다.

### 숫자와 걸러 들을 점

팀 전체로는 한 달에 풀 리퀘스트 11,000개를 운영 환경에 내보냈고, 10월에 한 개 이상 기여한 사람이 약 227명이며, 되돌린 비율이 약 0.5%로 내려앉았다고 한다. 정리 글이 직접 단서를 달았다. 이 수치는 되돌린 것만 센다. 다음 풀 리퀘스트에서 고친 버그는 들어가지 않는다. 숫자는 모두 강연자가 밝힌 자기 팀의 값이다.

![팀의 월별 병합 수 막대 그래프. 6월 809개에서 10월 10,926개까지](img/talk-11k-prs.jpg "grok bot team merged 11k PRs in oct. 6월 809개, 10월 10,926개. 영상 13:32. 출처: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

사례는 Electron 으로 만든 데스크톱 앱이다. 릴리스를 하루에 한 번쯤 내고, 릴리스가 나오면 에이전트가 앱을 사용자처럼 만져 보며 버그를 찾고 수정을 자동으로 병합한다. 내가 만지는 커널과 펌웨어에는 그대로 옮길 수 없는 부분이 있다.

| 강연의 방식 | 커널, 펌웨어에서는 |
|---|---|
| 주석 99% 금지 | 맞지 않는다. 잠금 규칙, 불변 조건, 하드웨어 특성은 주석으로 남긴다 |
| 앱을 실행해 확인 | 새니타이저 로그, 재현 프로그램의 출력, 수정 전후 대조가 그 자리에 온다 |
| 찾은 버그를 자동 병합 | 맞지 않는다. 사람의 검토와 서명이 있어야 들어간다 |
| 한 달에 11,000개 | 맞지 않는다. 받는 쪽이 검토하는 속도가 병목이다 |

피라미드와 순서는 분야를 가리지 않는다고 보았다. 어디까지 자동으로 넣느냐가 달라진다.

## 받는 쪽: T2 SDE 저장소에서 본 것

![T2 SDE 저장소 첫 화면. 폴더 목록과 최근 커밋](img/t2-repo.png "rxrbln/t2sde 저장소. 2026년 12월 1일에 본 화면. 출처: github.com/rxrbln/t2sde")

- 커밋 99,514개, 기여자 51명, 열린 이슈 207개, 열린 풀 리퀘스트 10개.
- 맨 위 커밋은 4시간 전의 `linux: up-next-spacemit-k3 patches` 였다.
- `.github/` 에는 `FUNDING.yml` 하나뿐이다. 이슈 템플릿도, 풀 리퀘스트 템플릿도, `CONTRIBUTING.md` 도 없다.
- README 가 개발자용 치트시트다. 소스 트리 갱신, 패키지 빌드, 오류 로그 위치, 패키지 만들기, 커밋 절차가 명령과 함께 적혀 있다. 새 패키지를 낼 때는 `t2 ci --cache <package>` 로 빌드 캐시를 같이 넣으라고 한다. 리뷰어가 의존성 정보를 볼 수 있게 하려는 것이다.
- 주 저장소는 SVN 이고 Git 은 편의를 위한 미러라고 적혀 있다.

### AGENTS.md

저장소 최상위에 `AGENTS.md` 가 있다. 272줄이고 제목이 Notes for AI Agents Working in This Tree 다. README 를 먼저 읽으라고 하고, 이 파일은 README 만으로는 드러나지 않는 함정을 다룬다고 밝힌다.

![AGENTS.md 의 첫 부분. Core rule: real fixes only](img/t2-agents-md.png "AGENTS.md. 2026년 12월 1일에 본 화면. 출처: github.com/rxrbln/t2sde/blob/main/AGENTS.md")

첫 절의 제목이 Core rule: real fixes only 다. 고친 것은 실제 크로스 컴파일에서 동작해야 하고, 그럴듯해 보이는 것으로는 안 된다고 한다. 하지 말라는 것은 이렇다.

1. 이해하지 못한 채 검사를 꺼서 오류를 없애기
2. 정말로 빠진 의존성을 플래그나 경로를 박아 넣어 우회하기
3. 테스트 빌드 없이 고쳤다고 말하기. 빌드로 확인하지 못한 수정은 커밋 제목 끝에 `, untested` 를 붙인다.

그 뒤로는 구체적이다. 가장 자주 반복되는 실수 목록, 주석과 패치 이름 규칙, 커밋 규칙, 디스크가 가득 차서 빌드가 대량으로 실패했던 일, 새 실패를 파고들기 전에 확인할 흔한 원인들이 이어진다. 커밋 규칙은 `<pkg>: ` 로 시작하는 한 줄 제목이고 트레일러를 붙이지 않는다. 승인 없이 커밋을 버리지 말라는 줄도 있다.

마지막 절은 Workflow that worked well 이다. 요약 화면이 아니라 실제 `.err` 로그에서 오류 문장을 읽을 것, 여러 패키지가 같은 모양으로 실패하면 하나씩 고치기 전에 묶어 볼 것, 여러 에이전트를 병렬로 돌릴 때 각자에게 무엇을 일러둘 것인지가 적혀 있다.

읽고 나서 든 생각은, 이 파일이 금지 목록이 아니라 실패 기록이라는 것이다. 항목마다 실제로 틀렸던 사례가 붙어 있다.

### 이슈와 라벨

![라벨 목록. bounty 라벨 여섯 개와 GitHub 기본 라벨 아홉 개](img/t2-labels.png "라벨 15개. 출처: github.com/rxrbln/t2sde/labels")

라벨은 15개다. GitHub 기본 라벨 아홉 개에 bounty 라벨 여섯 개(XS 10유로부터 XXL 200유로 이상까지)를 더한 것이 전부다.

![프로젝트 리더가 직접 연 이슈 목록. 109 results](img/t2-maintainer-issues.png "리더 본인이 연 열린 이슈 109개. 출처: github.com/rxrbln/t2sde/issues")

열린 이슈 207개 가운데 109개는 리더 본인이 연 것이다. X.org drivers to add or write, Some pkgs have outdated patches not applying 같은 제목이다. 이슈를 버그 접수 창구만이 아니라 할 일 목록으로 쓰고 있다. 최근 갱신된 이슈를 보면 대부분 라벨이 붙어 있지 않다.

### 현상금과 사람

README 끝에 현상금 제도가 있다. 리더가 bounty 라벨을 붙인 이슈를 해결하면 돈을 준다. 조건은 코드가 깔끔하고 빌드가 재현되고 동작할 것이다. 그리고 이렇게 적혀 있다.

> The bounties are meant to give back to the community, inspire next generation open source developers and not to feed automated LLM "AI" clankers. Therefore only real humans are eligible.

같은 저장소에 AI 에이전트용 규칙 파일이 있고, 현상금은 사람만 받을 수 있다. 도구로 쓰는 것과 보상의 대상은 따로 정해 두었다.

README 의 금액(S 10유로, M 25유로, L 50유로, XL 100유로)과 라벨의 금액(S 20유로, M 40유로, L 60유로, XL 120유로)이 다르다. 어느 쪽이 지금 기준인지는 확인하지 못했다.

### 대화 창구

t2linux.com 의 디스코드 아이콘은 초대 주소가 아니라 Patreon 게시물로 이어진다. 그 게시물을 열어 보지는 않았다. 사이트에 보이는 다른 창구는 GitHub 이슈, 메일 주소 하나, 유튜브다.

## 다른 두 곳의 규칙

### 리눅스 커널

`Documentation/process/coding-assistants.rst` 와 `generated-content.rst` 가 있다.

- AI 에이전트는 Signed-off-by 를 붙이면 안 된다. DCO 를 법적으로 인증할 수 있는 것은 사람뿐이다. 제출하는 사람이 AI 가 만든 코드를 전부 검토하고 기여 전체에 책임을 진다.
- AI 로 버그를 찾아 고칠 때의 절차가 번호로 적혀 있다. 먼저 절차 문서 전체를 읽을 것. 사소하지 않은 버그는 재현기를 만들어 진짜인지 확인할 것. 확인되지 않은 보고는 무시될 수 있다고 한다. 수정을 쓰고, 빌드해서 수정이 동작하는지 확인하고, 하지 못한 것을 밝힐 것.
- `generated-content.rst` 는 이유부터 적는다. 도구는 기여의 양을 늘릴 수 있는데, 리뷰어와 메인테이너의 시간은 부족한 자원이다. 그래서 기여의 어느 부분이 사람에게서 왔고 어느 부분이 도구에게서 왔는지 아는 것이 도움이 된다.
- 맞춤법 교정, 자동 완성, 이름 바꾸기, 포매팅은 범위 밖이다. 의미 있는 분량이 도구에서 나왔으면 범위 안이다. 변경 설명을 AI 로 쓴 것, 다른 언어에서 번역한 것도 예로 들어 있다. 애매하면 투명한 쪽을 택하라고 한다.

### shirudo

- 모든 기여는 사람을 나타내는 GitHub 계정에 묶여야 한다. AI 도구를 써도 되지만, 쓰지 않고 직접 쓴 것과 똑같이 개인이 책임진다.
- DCO 가 필수다.
- 처음이라면 첫 풀 리퀘스트 전에 짧은 이슈로 제안하라고 권한다. 리뷰에는 노력이 들고, 메인테이너는 이슈·풀 리퀘스트·토론에 답할 의무가 없다고 적는다.
- 이 프로젝트는 진입 장벽이 높으니 오픈소스나 eBPF 가 처음이면 맞지 않을 것이라고 첫머리에 밝힌다.

## 세 곳에서 겹치는 것

| | T2 SDE | 커널 | shirudo |
|---|---|---|---|
| AI 사용 | 허용. 에이전트용 규칙 파일이 있다 | 허용. 절차를 정해 두었다 | 허용 |
| 책임 | 현상금은 사람만 | 서명은 사람만 | 사람 계정만 |
| 검증 | 빌드하지 않았으면 `untested` 로 표시 | 재현기와 빌드 확인 | |
| 리뷰어의 시간 | 캐시를 같이 내라 | 부족한 자원이라고 명시 | 답할 의무가 없다고 명시 |

금지하는 곳은 없다. 셋 다 같은 세 가지를 요구한다. 책임지는 사람이 있을 것, 실제로 돌려 본 증거가 있을 것, 리뷰어의 시간을 아낄 것.

## AI 에이전트와 사람이 함께 참여하는 프로젝트가 갖출 것

만약 운영을 한다면 어떤 식으로 구성해야 하는지를 적는다. 해 본 것이 아니다. 강연의 피라미드 순서대로 넓은 층부터 적는다. 아래 층에서 걸러지는 것은 위 층의 일이 아니게 만드는 것이 기준이다.

### 1층: 구조

- 빌드와 테스트가 명령 하나로 돈다. 사람도 에이전트도 같은 명령을 쓴다.
- 디렉터리 이름만 보고 어느 코드가 어디에 속하는지 알 수 있게 나눈다.
- 임시방편과 쓰지 않는 코드를 남겨 두지 않는다. 저장소에 있는 것은 전부 본보기가 된다.
- 잘못 쓰기 쉬운 인터페이스는 문서로 경고하지 않고 인터페이스를 고친다.

### 2층: 기계가 하는 검사

글로 부탁하던 것을 여기로 옮긴다.

| 지키게 하고 싶은 것 | 글로 적는 대신 |
|---|---|
| 커밋에 사람의 DCO 서명 | 서명이 없는 커밋이 있으면 CI 가 실패한다 |
| 커밋 제목 형식 | 형식 검사 스크립트를 CI 에 넣는다 |
| 빌드가 되고 테스트가 통과할 것 | CI. 통과하지 않으면 병합할 수 없게 브랜치를 보호한다 |
| 코드 형식, 금지한 패턴 | 포매터와 린트. 진단 메시지에 무엇을 대신 쓸지 적는다 |
| 버그 보고에 버전, 환경, 재현 절차 | 이슈 양식의 필수 칸. 비우면 제출되지 않는다 |
| 풀 리퀘스트에 확인 방법 | 풀 리퀘스트 템플릿과, 그 칸이 비었는지 보는 검사 |

리뷰에서 같은 지적을 두 번 하게 되면 그것을 검사로 만든다. 이것을 운영 규칙으로 둔다.

### 3층: 실제로 돌려 본 증거

- 에이전트가 스스로 결과를 확인할 수 있는 길을 저장소에 둔다. 테스트, 재현 스크립트, 에뮬레이터에서 돌리는 방법.
- 풀 리퀘스트에는 실행한 명령과 출력을 붙인다. 버그 수정이면 수정 전에 문제가 재현된 것과 수정 후에 사라진 것을 같이 보인다.
- 확인하지 못한 것은 표시한다. T2 는 커밋 제목 끝에 `, untested` 를 붙인다. 같은 방식을 쓴다.
- 코드를 읽어서 안 것과 실행해서 확인한 것을 구분해 적게 한다.

### 4층: 글로 쓴 규칙

검사로 만들 수 없는, 판단이 필요한 것만 적는다. 짧게 유지한다.

| 파일 | 담을 것 |
|---|---|
| `README.md` | 무엇인지, 빌드와 테스트 명령 |
| `CONTRIBUTING.md` | 기여 경로, 사람 계정으로만 받는다는 것, AI 를 썼으면 밝힐 것, 큰 변경 전에 이슈로 방향을 물을 것, 답이 늦을 수 있다는 것 |
| `AGENTS.md` | 에이전트가 이 저장소에서 실제로 반복한 실수와 확인 방법. T2 처럼 사례와 함께 쌓는다. 내가 에이전트를 쓰다 틀린 것도 적는다 |
| `SECURITY.md` | 취약점을 알리는 비공개 경로 |
| `MAINTAINERS` 또는 `CODEOWNERS` | 어느 부분을 누가 보는지 |
| `LICENSE` | 라이선스 |

`AGENTS.md` 에 같은 항목이 계속 늘어나면 그것은 2층으로 내려보낼 신호다.

### 5층: 사람의 리뷰

- CI 가 통과한 것만 본다. 아래 층에서 걸러졌어야 할 것을 사람이 보지 않는다.
- 사람이 보는 것은 방향이 맞는지, 설계가 맞는지, 검사로 잡을 수 없는 것이다.
- 제출한 사람이 리뷰 질문에 답할 수 있어야 한다. 자기 변경을 설명하지 못하면 받지 않는다.
- 병합은 사람이 한다. 자동 병합은 두지 않는다.
- 누가 승인하면 들어가는지를 적어 둔다.

### 사람과 에이전트의 자리

| | 사람 | 에이전트 |
|---|---|---|
| 코드 작성 | 한다 | 한다 |
| 검증 실행 | 한다 | 한다. 결과를 증거로 남긴다 |
| 이슈 제안, 방향 논의 | 한다 | 사람이 내용을 확인하고 자기 이름으로 올린다 |
| 서명 | 한다 | 하지 않는다 |
| 리뷰 질문에 답 | 한다 | 사람이 답한다 |
| 병합 | 한다 | 하지 않는다 |
| 현상금 | 받는다 | 받지 않는다 |

기여는 사람 계정에 묶는다. 에이전트가 쓴 것도 그것을 올린 사람의 기여다.

### 이슈

- 열기 전에 기존 이슈를 검색하게 한다. 중복은 원본에 연결하고 닫는다.
- 라벨은 적게 둔다. 종류, 상태, 입문용.
- 재현 절차가 채워지지 않은 버그는 기한을 두고 닫는다.
- 내 할 일도 이슈로 적는다. T2 에서 본 방식이다. 밖에서 무엇이 필요한지 보이고 누가 가져가도 된다.
- 닫을 때는 이유를 한 줄 남긴다.
- 보안 문제는 공개 이슈로 받지 않는다.

### 디스코드

- 대화하는 곳으로만 쓴다. 코드는 저장소로만 받는다.
- 디스코드에서 정한 것은 이슈나 풀 리퀘스트에 다시 적는다. 채팅은 흘러간다. 에이전트도 채팅을 읽지 못한다. 기록은 저장소에 남긴다.
- 채널은 적게 시작한다. 공지, 일반, 개발, 도움 요청.
- 초대 주소를 README 에 둔다.
- 새 이슈와 풀 리퀘스트를 한 채널로 알린다.
- 버그는 채팅으로 받지 않고 이슈로 안내한다.

### 받는 양

강연의 팀은 풀 리퀘스트를 한 달에 11,000개 내보낸다. 오픈소스 저장소를 혼자 또는 몇 명이 운영하면 병목은 받는 쪽이다. 커널 문서가 리뷰어의 시간을 부족한 자원이라고 적은 것이 이 사정이다. 그래서 한 풀 리퀘스트는 한 가지 일만 하게 하고, 처음 기여하는 사람에게는 이슈로 먼저 묻게 하고, 약속하지 못할 응답 시간은 적지 않는다.

### 돈

후원을 받는다면 `FUNDING.yml` 로 연결한다. 현상금을 건다면 사람에게만 준다.

## 한 장으로

- 넓은 층부터 쓴다. 구조, 기계 검사, 실행 증거, 글, 사람의 리뷰
- 같은 지적을 두 번 하면 검사로 만든다
- 저장소에 남긴 것은 전부 본보기가 된다
- 사람 계정, 사람의 서명, 사람의 병합
- AI 는 허용하고 밝히게 한다
- 돌려 본 증거가 없으면 받지 않는다
- 대화는 디스코드, 기록과 코드는 저장소

## 참고문서

- [Das U-Boot (Wikipedia)](https://en.wikipedia.org/wiki/Das_U-Boot)
- [U-Boot: Handling of security vulnerabilities](https://docs.u-boot-project.org/en/latest/develop/security.html)
- [U-Boot: Sending patches](https://docs.u-boot-project.org/en/latest/develop/sending_patches.html)
- [U-Boot: Development Process](https://docs.u-boot-project.org/en/latest/develop/process.html)
- [All Code Is Slop (Except Mine), Lauren Tan (AI Engineer 정리 글)](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- [All Code Is Slop (Except Mine) 영상](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- [cursor/plugins: pstack](https://github.com/cursor/plugins/tree/main/pstack)
- [rxrbln/t2sde](https://github.com/rxrbln/t2sde)
- [t2sde: AGENTS.md](https://github.com/rxrbln/t2sde/blob/main/AGENTS.md)
- [t2sde: labels](https://github.com/rxrbln/t2sde/labels)
- [t2sde: 리더가 연 열린 이슈](https://github.com/rxrbln/t2sde/issues?q=is%3Aopen+is%3Aissue+author%3Arxrbln)
- [T2 SDE Linux Project](https://www.t2linux.com/)
- [Linux kernel: AI Coding Assistants](https://docs.kernel.org/process/coding-assistants.html)
- [Linux kernel: Kernel Guidelines for Tool-Generated Content](https://docs.kernel.org/process/generated-content.html)
- [shirudo: CONTRIBUTING.md](https://github.com/shirudo-dev/shirudo/blob/main/CONTRIBUTING.md)
