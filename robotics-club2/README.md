# Robotics Club — PCB Workshop Site

## ⚡ First thing to do — Add your videos

The site expects your videos inside a `videos/` folder in the project root.

1. Create a folder called `videos` inside `robotics-club2/`
2. Copy these two files into it — keep the exact filenames:
   - `voltage regulator.mp4`  (from C:\Users\user\Downloads\)
   - `knight chaser tutorial.mp4`  (from C:\Users\user\Downloads\)

That's it — the videos will appear automatically on each page.

## Project Structure
```
robotics-club2/
├── index.html              ← Landing page
├── pages/
│   ├── group1.html         ← Voltage Regulator
│   └── group2.html         ← Knight Chaser
├── videos/                 ← PUT YOUR MP4s HERE
│   ├── voltage regulator.mp4
│   └── knight chaser tutorial.mp4
├── css/
│   ├── style.css
│   └── workshop.css
├── js/main.js
└── vercel.json
```

## Deployment (GitHub → Vercel)

```bash
git init
git add .
git commit -m "PCB workshop site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/robotics-club.git
git push -u origin main
```

Then on vercel.com → New Project → import repo → Framework: Other → Deploy.

> Note: If your video files are large (>100MB), GitHub may reject them.
> In that case, upload to YouTube (Unlisted) and swap the <video> tag
> for a YouTube <iframe> embed in each group page.
