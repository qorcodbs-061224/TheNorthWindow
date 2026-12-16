# The North Window — 포트폴리오 웹사이트

정적 웹사이트라 서버 없이 어디든 올리면 바로 동작합니다.

## 폴더 구성
- index.html — 페이지 전체
- img/ — 이미지 (게임 화면, 캐릭터 표정, 아이콘)
- models/ — 3D 모델 (GLB를 base64로 감싼 .js)
- lib/ — three.js r128, GLTFLoader, OrbitControls

## 내 컴퓨터에서 미리 보기
3D 모델은 파일을 직접 더블클릭해서 열면 안 불러와질 수 있어요. 폴더 안에서:

    python -m http.server 8000

실행 후 브라우저에서 http://localhost:8000 접속.

## 배포
- GitHub Pages: 저장소에 이 폴더 내용을 올리고 Settings → Pages → Branch: main / root
- Vercel: 저장소를 Import → Framework Preset: Other → Deploy (빌드 설정 필요 없음)
- Netlify Drop: app.netlify.com/drop 에 이 폴더를 끌어다 놓기
