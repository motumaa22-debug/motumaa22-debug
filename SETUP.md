# GitHub Profile Repository Setup (`motumaa22-debug`)

Your GitHub profile files are prepared in `C:\Users\motuma\Downloads\motumaa22-debug`.

## 1. Create the Special Profile Repository on GitHub

1. Go to [github.com/new](https://github.com/new) while signed in as **`motumaa22-debug`**.
2. Set **Repository name** to **`motumaa22-debug`** (must match your GitHub username exactly—GitHub will show a badge saying *"You found a secret! motumaa22-debug/motumaa22-debug is a ✨special✨ repository"*).
3. Keep visibility **Public**.
4. Do **not** initialize with a README, `.gitignore`, or license (this folder already contains them).
5. Click **Create repository**.

## 2. Push Your Profile Files

Run these commands in PowerShell from this directory:

```powershell
cd C:\Users\motuma\Downloads\motumaa22-debug
git branch -M main
git remote add origin https://github.com/motumaa22-debug/motumaa22-debug.git
git push -u origin main
```

## 3. Recommended Profile Polish on GitHub

1. **Edit Profile Bio & Details** (`https://github.com/settings/profile`):
   - **Name:** `Motuma Abebe`
   - **Bio:** `CS Student @ Jimma Institute of Technology (2027) · Full-Stack Web (React, Vite, PHP, MySQL) & AI Applications`
   - **Company:** `Jimma Institute of Technology`
   - **Location:** `Ethiopia`
   - **Website:** Your deployed portfolio URL (e.g., Vercel/Netlify URL for `motuma-portfolio`)
2. **Pin Your Top Repositories** (on your profile page -> *Customize your pins*):
   - `motuma-portfolio`
   - `knowledgehub`
   - `food_delivery`
3. **Create & Push Missing Project Repos (if not on GitHub yet):**
   - Check `https://github.com/motumaa22-debug/knowledgehub` and `https://github.com/motumaa22-debug/food_delivery` to make sure both repositories are public and have their `README.md` pushed so every link on your profile resolves cleanly.
