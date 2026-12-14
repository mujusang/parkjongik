# ⚔️ 지안이의 퀴즈 배틀 (웹 버전)

아이패드 미니 크롬·사파리에서 여는 지안이 전용 퀴즈 앱입니다.
기록(코인·XP·미션·갤러리·체스·자유시간)은 서울 서버(Supabase `gaonjari-backend` Edge Function `jian`)를 거쳐
피클 미니앱과 같은 값을 봅니다.

- 주소: https://mujusang.github.io/jian-quiz/
- 홈 화면에 추가하면 전체화면 앱처럼 열립니다(아이콘·manifest 포함).
- `나래 연결` 버튼은 피클 앱에서만 동작합니다. 웹에서는 안내 문구가 뜹니다.

원본은 `mini-apps/jian-quiz-hero/index.html` 이고, 이 폴더는 `work/jian-sync/build.py` 가 만든 배포본입니다.
직접 고치지 말고 원본을 고친 뒤 빌드하세요.
