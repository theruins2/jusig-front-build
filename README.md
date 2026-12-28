# jusig-front-build
GitHub Pages 퍼블리싱용 빌드 결과물. 직접 수정하지 말고 jusig-front에서 빌드해 덮어쓴다.

- `index.html`, `config.js`(빌드 시 주입된 Netlify API 주소), `.nojekyll`
- GitHub Pages 설정: Settings → Pages → Branch `main`, 폴더 `/ (root)`
- API 주소가 바뀌면 jusig-front에서 `JUSIG_API_BASE`를 바꿔 다시 빌드한다.
