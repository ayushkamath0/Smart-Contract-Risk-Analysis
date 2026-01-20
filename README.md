# Google Colab Projects

This repository contains Google Colab notebooks exported from:
- [Notebook 1](https://colab.research.google.com/drive/1bxSkz7hR-FhNV6yOEKSUTQrKDQU6FABu?authuser=1)
- [Notebook 2](https://colab.research.google.com/drive/1hRT4G6ySHG5-Y8rni7XKWxClmPZCvYGE?usp=sharing)

## How to Export and Publish

### Step 1: Download Notebooks from Colab

For each notebook:
1. Open the notebook in Google Colab
2. Go to **File** → **Download** → **Download .ipynb**
3. Save the downloaded `.ipynb` file to this repository folder

### Step 2: Rename Files (Optional)

Rename the downloaded files to meaningful names, for example:
- `notebook1.ipynb` or `project1.ipynb`
- `notebook2.ipynb` or `project2.ipynb`

### Step 3: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Name your repository (e.g., `colab-projects`)
4. **Don't** initialize with README, .gitignore, or license (we already have these)
5. Click **Create repository**

### Step 4: Push to GitHub

**Option A: Using Git Bash (recommended)**

Open Git Bash and run:

```bash
# Navigate to this directory
cd ~/colab-to-github
# Or if you're in Windows: cd /c/Users/Ayush/colab-to-github

# Initialize git repository (if not already done)
git init

# Add the notebook files
git add *.ipynb
git add README.md .gitignore

# Commit the changes
git commit -m "Add Google Colab notebooks"

# Add your GitHub repository as remote (replace YOUR_USERNAME and YOUR_REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Option B: Using PowerShell**

Open PowerShell in the project directory and run:
```powershell
cd C:\Users\Ayush\colab-to-github
.\publish_to_github.ps1
```

Then manually add the remote and push:
```powershell
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

## Alternative: Direct Export from Colab

You can also use Colab's built-in GitHub integration:
1. In Colab, go to **File** → **Save a copy in GitHub**
2. Select your repository and commit the changes

## Requirements

If your notebooks have specific dependencies, create a `requirements.txt` file listing them.

