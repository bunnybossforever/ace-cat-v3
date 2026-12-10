# Ace 99 percentile CAT

Apple iOS-styled CAT exam tracker designed for the **OnePlus 11R** tall display (`20.1:9`), packaged for GitHub Actions APK builds.

## Included Features
1. **Header**: `Ace 99 percentile CAT` with sticky Apple frosted-glass navigation.
2. **Home Tab**:
   - Month-wise task list and summary metrics (Month Tasks, Planned Hours, Completion %).
   - **+ Add Schedule** button opening an iOS bottom sheet with **Subject** (`VARC`, `DILR`, `Quant`, `Mock`), **Date**, **Time**, **Hours stepper & quick presets**, and a **Topic & Notes** text box.
   - Instant display inside the matching month on Home, complete with completion toggle and **Delete (`✕`)** button.
3. **Analytics Tab**:
   - Interactive breakdowns by **Section-wise**, **Topic-wise**, **Week-wise**, and **Month-wise** hours.
4. **Error Log Tab**:
   - **+ Add Error** popup with Subject selector (`VARC`, `DILR`, `Quant`, `Mock`), text box, and **Delete (`✕`)** buttons, plus automatic capture of any app/API runtime errors.
5. **Gemini AI Tab**:
   - Dedicated fourth tab powered by Google Gemini AI (`gemini-2.5-flash`) with context from your scheduled tasks and error log.

## Build on GitHub
1. Extract this ZIP file.
2. *(Optional)* Place your square app logo as `www/icon.png` so GitHub Actions sets your Android launcher icon automatically.
3. Upload all files (`.github/workflows/build.yml`, `www/index.html`, `package.json`, `capacitor.config.json`, `README.md`) to your GitHub repo and commit.
4. Download `ace-cat-apk.zip` from **Actions > Build APK > Artifacts**.
