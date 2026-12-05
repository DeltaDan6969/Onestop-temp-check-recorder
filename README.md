# TempTracker - Daily Food Temperature Check Sheet & Compliance

A responsive web application and Android app to track daily food core and T1 holding temperatures for food safety and HACCP compliance.

## ✨ Features

- **Matches Onestop Daily**: same look as the staff task app (dark header, cards, orange accents, bottom navigation, light and dark themes), on phones, tablets and desktops.
- **Fast real readings**: big number boxes for Core and T1 on every product; Enter jumps to the next box. Each reading is time-stamped.
- **Pass / too low at a glance**: cards turn green or red against the safe minimums (Core 200°C and T1 81°C by default, changeable under Products).
- **Corrective actions**: a reading below the minimum asks what was done (reheated, discarded, removed from sale…), and the day is flagged until it is filled in.
- **Progress**: checked / still to check / need action, with filters and product search.
- **History**: every saved day, with any that still need action highlighted.
- **Products**: add, rename, recategorise or remove products.
- **Exports**: printable A4 sheet (PDF) with corrective actions and signature lines, and CSV for one day or all days.
- **Saves automatically** on the device (browser storage). Data from the previous version carries over.

---

## 🐙 How to Fix the GitHub Pages Error & Host

The error `Error: No such file or directory @ dir_chdir0 - /github/workspace/docs` happened because GitHub Pages was configured to look for a `/docs` folder.

We have now added:
1. `/docs/index.html` (for `/docs` configuration)
2. `/index.html` (for `/ (root)` configuration)
3. `.nojekyll` (disables Jekyll static site processing errors)

### Steps to Deploy on GitHub Pages:

1. **Push the updated code to GitHub**:
   ```bash
   git add .
   git commit -m "Add docs folder and nojekyll for GitHub Pages"
   git push origin main
   ```

2. **Check your GitHub Pages Settings**:
   - Go to your repository on **GitHub.com**.
   - Click on the **Settings** tab.
   - In the left sidebar, click **Pages** (under "Code and automation").
   - Under **Build and deployment > Source**: choose **Deploy from a branch**.
   - Under **Branch**:
     - Choose `main` (or `master`).
     - In the folder dropdown, you can select **`/docs`** OR **`/ (root)`** — **both now work!**
   - Click **Save**.

3. **Verify the Build**:
   - Go to the **Actions** tab in your repository.
   - You will see the **pages-build-deployment** workflow run and turn **green (Success)**.
   - Your live site URL will be:
     `https://<your-username>.github.io/<repo-name>/`
