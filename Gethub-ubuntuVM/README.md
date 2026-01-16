# Ubuntu 24.04 GitHub Codespace VM

This repository contains a GitHub Codespaces configuration for a **full Ubuntu 24.04 (Noble Numbat)** environment.

## Features
- **Ubuntu 24.04 LTS**: The latest Long Term Support release.
- **Graphical Desktop**: Accessible via the browser using noVNC.
- **Pre-installed Tools**: `git`, `zsh`, `build-essential`, `htop`, `vim`, etc.
- **VS Code Extensions**: Python, C++, and Git helpers pre-configured.

## How to use

1. **Push to GitHub**:
   - Create a new repository on GitHub.
   - Run the following commands:
     ```bash
     git init
     git add .
     git commit -m "Initial commit: Ubuntu 24.04 Codespace"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
     git push -u origin main
     ```

2. **Launch Codespaces**:
   - Go to your repository on GitHub.
   - Click the **Code** button.
   - Switch to the **Codespaces** tab.
   - Click **Create codespace on main**.

3. **Access the Desktop GUI**:
   - Once the Codespace starts, VS Code will open in your browser.
   - Look for a notification or go to the **Ports** tab in the bottom panel.
   - Click the "Open in Browser" icon for port **6080** (Desktop noVNC).
   - This will open a new tab with your Ubuntu desktop!

## Troubleshooting
- If the desktop doesn't appear immediately, wait a minute for the initial setup to complete.
- You can access the terminal directly in VS Code as well.
