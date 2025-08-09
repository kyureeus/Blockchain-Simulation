# Blockchain Simulator — GitHub Pages Ready

This repo hosts a single-page **Blockchain Simulator** for teaching blocks, hashes, mining, and basic consensus.  
It is **static** (HTML/CSS/JS only) and deploys perfectly on **GitHub Pages**, **Netlify**, or **Vercel**.

---

## 🚀 Quick Deploy (GitHub Pages)

1. Create a **new public repo** on GitHub (e.g., `blockchain-simulator`).
2. Upload these files (or drag-and-drop the ZIP contents).
3. Go to **Settings → Pages**  
   - **Source**: *Deploy from a branch*  
   - **Branch**: `main` (or `master`) • **Folder**: `/ (root)`  
4. Wait 1–2 minutes. Your site will be live at:  
   `https://<your-username>.github.io/<repo-name>/`

> Tip: The `.nojekyll` file is included to prevent Jekyll from altering assets.

---

## ▶️ Local Preview

Just open `index.html` in your browser — no build step required.

---

## 🌐 Other Free Hosting Options

### Netlify
- Go to https://app.netlify.com → **Add new site → Deploy manually**
- Drag-and-drop the folder containing `index.html`  
- Done. You’ll get a URL like `https://<site-name>.netlify.app`

### Vercel
- Go to https://vercel.com → **New Project** → Import your GitHub repo
- Framework preset: **Other** (static)
- Deploy. You’ll get `https://<project-name>.vercel.app`

---

## 🔗 LMS Embed (iframe)

You can embed the simulator in your LMS assignment page using an iframe:

```html
<iframe
  src="https://<your-username>.github.io/<repo-name>/"
  width="100%"
  height="850"
  style="border:0; border-radius: 12px; box-shadow: 0 10px 25px rgba(2,6,23,0.06);">
</iframe>
```

---

## 🧪 Student Submission Flow (Summary)

1. Open the simulator link from the LMS.  
2. Perform required actions (add/mine blocks, add nodes, test validity).  
3. Click **Share** → enter **Name** and **Roll Number** → export **PNG** or **PDF**.  
4. Submit the file to **GitHub Classroom** repository with a clear commit message.

> Detailed instructions and rubric: see **ASSIGNMENT.md**.

---

## 📄 Credits
- Built by the course team for educational use.
- Uses: TailwindCSS (CDN), CryptoJS (hashing), html2canvas + jsPDF (export).
