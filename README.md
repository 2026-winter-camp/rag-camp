# 2026 겨울 SWAI 캠프

내 문서에 대해 질문하면 근거를 찾아 답해주는 RAG 서비스를 5일 동안 만듭니다.

📖 **수업 자료**: [2026학년도 방학중 캠프(SWAI개발)](https://bssmmrchoi.notion.site/2026-SWAI-41d5922bc80581e592a6e2e72d3b7b99)

## 시작하기 (1일차에 한 번)

1. 이 페이지 위쪽의 **Use this template → Create a new repository**를 누른다.
2. **Owner는 내 계정**, 이름은 `rag-camp`, 공개 범위는 **Private**을 고르고 만든다.
3. VS Code의 명령 팔레트(Mac `⌘⇧P`, Windows `Ctrl+Shift+P`)에서 **Git: Clone → Clone from GitHub**를 고른다. 로그인한 뒤 내 `rag-camp`를 선택하고 **홈 폴더**에 저장한다.
4. VS Code에서 폴더를 열고, 터미널에서 키 파일을 만든다.

```bash
cd ~/rag-camp
cp .env.example .env
```

5. `.env`에 선생님이 나눠준 키를 입력한다.

## 폴더 안내

| 폴더 | 일차 | 들어 있는 것 |
| --- | --- | --- |
| `day1/` | 1일차 | Jupyter용 Dockerfile |
| `day2/` | 2일차 | 사진용 Dockerfile, 연습용 사진, 웹 화면 HTML |
| `day3-5_rag-service/` | 3~5일차 | docker-compose.yml, 웹 화면 HTML. **최종 제출물** |

노트북(`.ipynb`)과 서버 코드(`main.py`)는 수업에서 직접 만든다.

## 제출하기

1. 내 저장소의 **Settings → Collaborators**에서 선생님을 초대한다.
2. VS Code 터미널에서 코드를 커밋하고 올린다.

```bash
cd ~/rag-camp
git status        # .env가 목록에 없는지 꼭 확인!
git add .
git commit -m "1~3일차 실습"
git push
```

3. 내 저장소 주소를 제출한다.

## 약속

- API 키는 `.env`에만 쓴다. 코드, 노트북, 캡처에 쓰지 않는다.
- 얼굴, 이름표, 전화번호가 보이는 사진은 찍지도 올리지도 않는다.
- 키를 실수로 올렸다면 파일을 지우지 말고 바로 선생님께 알린다.
