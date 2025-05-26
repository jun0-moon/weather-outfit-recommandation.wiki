## 🖥️ 프론트엔드(Frontend) 실행 방법
1. **frontend 폴더로 이동**

   ```bash
   cd frontend
   ```

2. **필요한 패키지 설치**

   ```bash
   npm install
   ```

   - 의존성 패키지들을 자동으로 설치합니다.

3. **개발 서버 실행**
   ```bash
   npm start
   ```
   - 브라우저에서 자동으로 `http://localhost:3000`이 열립니다.

---

### ⚡️ 참고/문제 해결

- **Node.js가 설치되어 있어야 합니다.**
  ```bash
  node -v
  npm -v
  ```
- **포트 충돌 시**
  ```bash
  PORT=4000 npm start
  ```
- **에러가 발생하면 터미널의 에러 메시지를 확인하세요.**

---

**Tip:**

- frontend 폴더에 `package.json`이 반드시 있어야 합니다.
