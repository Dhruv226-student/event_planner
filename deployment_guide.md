# Deployment Guide: Event Planner to GitHub Pages

I have initialized a Git repository and made your first commit for the **Event Planner** industry folder. You are now ready to push this to GitHub and go live!

## 🚀 Step 1: Create a GitHub Repository

1.  Log in to your GitHub account: [github.com](https://github.com/)
2.  In the top-right corner, click **+** and select **New repository**.
3.  **Repository Name:** `event-planner` (or any name you prefer).
4.  **Visibility:** Keep it **Public** (required for free GitHub Pages).
5.  **Important:** Do **NOT** initialize with a README, license, or .gitignore (since we've already done that locally).
6.  Click **Create repository**.

## 📤 Step 2: Push Your Code

Open your terminal in `e:\dhruv\clientreach\organized_industries\event_planner` and run these three commands (copy them from your GitHub "Quick Setup" page):

```powershell
# 1. Link your local project to the GitHub repo (Replace YOUR-URL)
git remote add origin https://github.com/nakshatrajewels55-sketch/event-planner.git

# 2. Rename the main branch
git branch -M main

# 3. Push your code
git push -u origin main
```

## 🌐 Step 3: Go Live on GitHub Pages

1.  In your GitHub repository, go to the **Settings** tab.
2.  On the left sidebar, click **Pages**.
3.  Under **Build and deployment** > **Source**, ensure it is set to **Deploy from a branch**.
4.  Under **Branch**, select **main** and the folder **/(root)**.
5.  Click **Save**.

> [!TIP]
> Your site will be live at: `https://nakshatrajewels55-sketch.github.io/event-planner/`
>
> **Note on "Public" folder:** 
> For simple HTML sites, we keep the `index.html` in the **root** of the repository so your website address is as short as possible. If you move them to a `public/` folder, your address would become `.../public/index.html`. 

## ✅ Verification Checklist
- [ ] Is `index.html` at the root of the repository? (Yes, it is now)
- [ ] Is the repository Public?
- [ ] Are all navigation links working? (Check if they are relative links like `href="portfolio.html"`)
