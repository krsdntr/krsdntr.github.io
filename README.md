# Krisdiantoro — Personal Academic & Portfolio Landing Page

Zero-dependency static portfolio highlighting research at IPB University & BRIN alongside three open projects:

- **ChemFlow v1.2** — https://krsdntr.github.io/chemflow/
- **Biopygeon v2.1** — https://github.com/krsdntr/biopygeon
- **PadiManager v1.2.1** — https://padimanager.pages.dev/

## Publishing Live

### Option A: GitHub Pages (`https://krsdntr.github.io/`)
1. Create a new **public** repository on GitHub named **`krsdntr.github.io`**.
2. Push this local repository:
   ```powershell
   cd D:\app\krsdntr.github.io
   git remote add origin https://github.com/krsdntr/krsdntr.github.io.git
   git push -u origin main
   ```
3. GitHub Pages automatically serves the `main` branch at `https://krsdntr.github.io/`.

### Option B: Cloudflare Pages
```powershell
cd D:\app\krsdntr.github.io
npx wrangler pages deploy . --project-name=krsdntr-portfolio
```
