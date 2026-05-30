# GitHub Open Source Setup Commands
# ==========================================
# Run these commands in a new terminal to push your project to GitHub

# Step 1: Open a new terminal and navigate to the project directory
cd D:\forecast\release\icdm2026_rams

# Step 2: Initialize Git repository (if not already done)
git init

# Step 3: Configure Git user (replace with your info)
git config user.name "Your GitHub Username"
git config user.email "your.email@example.com"

# Step 4: Add all files to staging
git add .

# Step 5: Create initial commit
git commit -m "Initial commit: RAMS ICDM 2026 implementation"

# Step 6: Login to GitHub CLI (choose one method)

# Option A: Interactive login via browser
gh auth login --hostname github.com

# Option B: Using Personal Access Token
# gh auth login --hostname github.com --token YOUR_TOKEN_HERE

# Step 7: Create GitHub repository
gh repo create RAMS-ICDM2026 --public --source=. --remote=origin --push

# ==========================================
# Alternative: If you prefer using Git URL instead of GitHub CLI
# ==========================================

# After step 5, you can manually create a repo on GitHub.com and run:
# git remote add origin https://github.com/YOUR_USERNAME/RAMS-ICDM2026.git
# git branch -M main
# git push -u origin main
