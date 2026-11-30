# Simple To-Do List

A beginner-friendly To-Do List web app built with plain **HTML**, **CSS**, and **JavaScript** (no frameworks or build tools required).

## Features
- Add new tasks
- Mark tasks as completed
- Delete tasks
- Filter by **All**, **Active**, or **Completed**
- Automatically saves tasks in your browser's `localStorage`

## Project Files
- `index.html` — Page structure
- `style.css` — Layout and visual styling
- `script.js` — App logic and `localStorage` saving

## Preview Locally
Just double-click `index.html` to open it in your browser!

## How to Deploy on GitHub Pages (Step-by-Step)
1. **Create a new repository on GitHub**
   - Go to [github.com](https://github.com) and click **New repository**.
   - Name it something like `simple-todo-list`, keep it **Public**, and click **Create repository**.
2. **Upload your files**
   - **Option A (No terminal needed):** Click **uploading an existing file** on GitHub, drag `index.html`, `style.css`, `script.js`, and `README.md` into the browser, and click **Commit changes**.
   - **Option B (Using Git in terminal):**
     ```bash
     git init
     git add .
     git commit -m "Initial commit: simple to-do list"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/simple-todo-list.git
     git push -u origin main
     ```
3. **Turn on GitHub Pages**
   - Open your repository on GitHub and click **Settings** → **Pages**.
   - Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
   - Select the `main` branch and `/ (root)` folder, then click **Save**.
4. **Visit your live site**
   - Wait 1–2 minutes and refresh the **Pages** settings page to see your live URL:
     `https://YOUR_USERNAME.github.io/simple-todo-list/`
