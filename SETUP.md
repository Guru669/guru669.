# 3D Animated GitHub Profile README - Setup Instructions

## Folder Structure

```
guru669-profile-3d/
├── README.md              # Main profile README (place this in your username repo)
├── SETUP.md               # This file
└── assets/
    ├── hero-banner.svg          # 3D hero banner with particles
    ├── 3d-laptop.svg            # Animated 3D laptop
    ├── 3d-workspace.svg         # 3D developer workspace
    ├── tech-stack-banner.svg    # Tech stack section banner
    ├── stats-banner.svg         # Statistics section banner
    ├── contribution-globe.svg   # 3D contribution globe
    ├── projects-banner.svg      # Projects section banner
    ├── achievements-banner.svg   # Achievements section banner
    ├── contact-banner.svg       # Contact section banner
    ├── footer-animation.svg     # Animated footer
    └── icons/
        ├── python.svg
        ├── java.svg
        ├── javascript.svg
        ├── typescript.svg
        ├── react.svg
        ├── html5.svg
        ├── css3.svg
        ├── tailwind.svg
        ├── nodejs.svg
        ├── fastapi.svg
        ├── mongodb.svg
        ├── mysql.svg
        ├── git.svg
        ├── github.svg
        └── vscode.svg
```

## Upload Instructions

### Step 1: Create the GitHub Repository

1. Go to [GitHub New Repository](https://github.com/new)
2. **Repository name:** `guru669` (exactly your username - this is required for profile README)
3. Make it **Public**
4. Click "Create repository"

### Step 2: Upload Files

#### Option A: Using GitHub Web Interface (Recommended)

1. In your new repository, click "Add file" → "Upload files"
2. Upload `README.md` from this folder
3. Create a folder named `assets` by clicking "Add file" → "Create new file" and name it `assets/.gitkeep`
4. Inside the `assets` folder, upload all SVG files:
   - hero-banner.svg
   - 3d-laptop.svg
   - 3d-workspace.svg
   - tech-stack-banner.svg
   - stats-banner.svg
   - contribution-globe.svg
   - projects-banner.svg
   - achievements-banner.svg
   - contact-banner.svg
   - footer-animation.svg
5. Create an `icons` folder inside `assets`
6. Upload all icon SVGs to `assets/icons/`
7. Commit with message: "Add 3D animated profile README"

#### Option B: Using Git Command Line

```bash
cd F:\github\guru669-profile-3d
git init
git add .
git commit -m "Add 3D animated profile README"
git branch -M main
git remote add origin https://github.com/guru669/guru669.git
git push -u origin main
```

### Step 3: Customize Your Profile

Edit `README.md` and replace the placeholders:

1. **LinkedIn:** Replace `YOUR_LINKEDIN` with your actual LinkedIn profile URL
2. **Email:** Replace `YOUR_EMAIL@example.com` with your email
3. **Project Links:** Replace `REPO_NAME` in project headers with actual repository names:
   ```markdown
   [MyML Studio](https://github.com/guru669/your-repo-name)
   ```

### Step 4: Verify

1. Visit `https://github.com/guru669` (your profile)
2. The 3D animated README should appear at the top of your profile

## Important Notes

- The repository **must** be named exactly `guru669` for the README to appear on your profile
- All SVG animations use CSS animations that work in GitHub's Markdown renderer
- The dark theme uses: `#0a0a0a` (background), `#00D4FF` (cyan), `#8B5CF6` (violet), `#06B6D4` (teal)
- GitHub statistics will automatically populate once the repository is live

## Troubleshooting

### SVGs not loading?
- Ensure all file paths in README.md match exactly with uploaded file names
- File names are case-sensitive on GitHub

### Stats not showing?
- Visit the GitHub stats service URL once to activate it for your account
- It may take a few minutes for stats to populate

### Repository name issue?
- If you already have a repo named `guru669`, you can rename it temporarily, create this one, then move content

## Enjoy Your New 3D Profile! 🚀

Built with ❤️ for GURU.DEV
