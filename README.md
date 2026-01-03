# GPT_2_Small

Author: Patrick Stingley  
Repo: GPT_2_Small

---

## Overview

**GPT_2_Small** is a utility for easily initializing a new GitHub repository from your current working directory. It simplifies local project-to-GitHub setup by automating the following tasks:

- Initializing a `git` repository (if it doesn't exist)
- Detecting and ignoring large files
- Generating a high-quality `README.md` file using OpenAI GPT-4
- Creating and/or linking a GitHub repository via GitHub CLI (`gh`)
- Making the initial commit and pushing all code to the new GitHub repo

---

## Simple Explanation

Run the script in your project folder, answer a couple of prompts, and your code will be initialized for GitHub, with a professionally generated README. The script also helps ensure large files aren't accidentally committed and that your repo is ready to share.

---

## Usage Ideas

- **For educators:** Quickly package class examples or assignments with clear documentation.
- **For developers:** Instantly publish code with a high-quality README, especially for hackathons or prototypes.
- **For students:** Simplify workflow of pushing first projects to GitHub.
- **For anyone:** Save time manually setting up and documenting new repos.

---

## How to Use

1. Make sure you have Python, `pip`, and [GitHub CLI (`gh`)](https://cli.github.com) installed and authenticated.
2. Place `create_github_repo.py` in your project directory.
3. Run:

   ```bash
   python create_github_repo.py
   ```

4. Follow prompts for repo name and whether it is public or private.
5. The script will take care of the rest: check environment, ignore large files, generate a `README.md`, set up git, push code, and show the repo link.

---

## File Summary

### create_github_repo.py

```python
# All-in-one script to automate GitHub repo creation from a local folder:
# - Checks/installs OpenAI python package.
# - Checks if the GitHub CLI (`gh`) is installed and authenticated.
# - Scans for large files (warns for ≥50MB, blocks files over 100MB by auto-adding them to .gitignore).
# - Generates a professional README via OpenAI's GPT API, based on the folder contents.
# - Initializes git repo if needed.
# - Adds and commits all files, switching to `main` branch.
# - Creates or links to a GitHub repo under the current user's account (pstingley), sets remote.
# - Pushes initial commit to GitHub.
# - Provides the final GitHub repo URL.
# - Interactive, prompts for repository name and visibility.

# Main functions:
# - ensure_openai_installed: Ensures OpenAI Python module is present.
# - ensure_gh_ready: Ensures GitHub CLI is installed and authenticated.
# - scan_large_files, update_gitignore, handle_large_files: Manages large files, blocks those ≥100MB.
# - summarize_files, build_readme: Uses OpenAI to generate and write README.md based on Python files.
# - is_git_repo, has_remote: Detects git status.
# - main: Orchestrates workflow, handles user input.
```

---

## Requirements

- **Python 3.7+**
- **`pip`** (for installing dependencies)
- **`gh`** ([GitHub CLI](https://cli.github.com))
- **GitHub account** (authenticated with CLI)
- **OpenAI API key** (expects proper environment configuration for authentication when generating README)

---

## Notes

- The script will attempt to install the OpenAI Python package if missing.
- It uses OpenAI GPT-4.1 model for README generation; appropriate API access is required.
- All GitHub repo operations are performed for the user `pstingley`. Modify user/remote settings as needed for your workflow.
- Warns about files ≥50MB; files ≥100MB are automatically git-ignored.
- The script is interactive and safe, performing checks before making changes.

---

## License

Code is provided as-is by Patrick Stingley. See the repository for license details.

---

**Questions?**  
Open an issue or contact [Patrick Stingley](https://github.com/pstingley).