# Setup & Deployment Guide — `Diyali14/Diyali14`

## 1. Replace Your LinkedIn URL
Open `README.md` and replace `YOUR-LINKEDIN-SLUG` in:
```html
https://www.linkedin.com/in/YOUR-LINKEDIN-SLUG/
```

## 2. Publish to GitHub
Run these commands from inside the extracted `Diyali14` folder:
```bash
git init
git branch -M main
git add .
git commit -m "feat: elite minimal lavender GitHub profile + automation"
git remote add origin https://github.com/Diyali14/Diyali14.git
git push -u origin main --force
```
*(If you already have a local clone of `Diyali14/Diyali14`, simply copy `README.md`, `assets/`, and `.github/` into it, then `git add . && git commit -m "feat: redesign profile" && git push`.)*

## 3. Enable GitHub Actions Write Permissions
1. Go to **https://github.com/Diyali14/Diyali14/settings/actions**
2. Scroll to **Workflow permissions**.
3. Select **Read and write permissions** and click **Save**.

## 4. Trigger Initial Workflows
1. Go to the **Actions** tab in `Diyali14/Diyali14`.
2. Run **Generate Contribution Snake** (`Run workflow`) — this creates the `output` branch and your custom lavender snake SVG.
3. Run **Generate 3D Contribution Graph** (`Run workflow`) — this generates your 3D isometric contribution graph.

## 5. Optional: Enable WakaTime Coding Stats
1. Create a free account at [wakatime.com](https://wakatime.com) and install the IntelliJ IDEA / VS Code plugin.
2. Copy your WakaTime API Key.
3. Go to **Settings → Secrets and variables → Actions → New repository secret**.
4. Name: `WAKATIME_API_KEY`, Value: `<your-key>`.
5. Run **Update WakaTime Stats (Optional)** from the Actions tab.
