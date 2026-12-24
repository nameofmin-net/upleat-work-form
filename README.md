# upleat-work-form

유플리트 웹사이트의 Work 상세와 Journal 글을 정해진 순서로 입력하는 폼입니다.

- Work 상세: https://nameofmin-net.github.io/upleat-work-form/
- Journal: https://nameofmin-net.github.io/upleat-work-form/journal.html
- 저장: 비공개 저장소 `nameofmin-net/upleat-work-data`에 커밋됩니다. 쓰는 사람은 연결할 필요가 없습니다. 폼은 저장 서버(Cloudflare Worker `upleat-work-api`)로만 읽고 쓰고, GitHub 토큰은 그 서버의 비밀값에만 있습니다. 이 페이지에는 토큰이 없습니다.
- 저장 서버 소스는 이 저장소에 없습니다(로컬 `261223_work상세_입력폼/worker/`). 토큰을 바꿀 때는 그 폴더에서 `pbpaste | npx wrangler@4 secret put GH_TOKEN`.
- 이 저장소에는 화면 파일만 있고, 입력된 내용은 없습니다.
- `blocks.js`는 미리보기에 쓰는 사이트 컴포넌트(섹션·Q&A·표·도식 16종)를 묶은 빌드 결과물입니다.
