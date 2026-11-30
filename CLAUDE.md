# CLAUDE.md — 나나덤 홀덤 기록표

- 앱은 `index.html` 하나로 된 모바일 웹앱이고, GitHub Pages(https://4kto8k.github.io/NANADEM-memo/)로 배포돼요. main에 올리면 바로 반영돼요.
- 사용자는 개발자가 아니에요. 한국어, 쉬운 말로 화면에 보이는 이름(버튼·메뉴)으로 설명해요.

## Supabase (2026-11-30 기준)

- DB: 프로젝트 **`nana-series`** (ref `zvqkzljqnsfxknvhhafr`, 조직 BIM 1 TEAM, 서울). 나나쥴·나나씬과 같이 써요. 표 이름은 모두 `holdem_`으로 시작하고, 자세한 설명은 `supabase/README.md`에 있어요.
- 2026-11-30에 `NoMoreHalliGalli`(`vzbjcrdfgcdsnoppcbxn`)에서 이사했어요. 거기 남은 `holdem_*` 표는 옛 사본이라 쓰지 않아요.
- 같은 `holdem_` 이름이지만 `holdem_rooms`, `holdem_config`는 다른 앱(친구들과 하는 홀덤, 보관됨) 것이에요. 이 앱과 관계없어요.
- 공개용(publishable) 키만 코드에 있어요. 쓰기는 딜러 비밀번호를 확인하는 함수로만 돼요. 비밀 키는 커밋하지 않아요.
- 커밋 작성자는 기본값(Claude)을 그대로 써요.
