# Working on the WeOne site from another PC

GitHub (`weonetec/official`) is the shared copy. Every PC gets its files from there, and the website updates from there.

| Branch | Website |
|---|---|
| `staging` | https://weone.tech/staging/ (for checking) |
| `main` | https://weone.tech (the real site) |

## One-time setup
1. The owner of the `weonetec` GitHub account invites you: repository → Settings → Collaborators → Add people. Accept the email invite.
2. Install Git from https://git-scm.com.
3. In a terminal, run:
   ```
   git clone -b staging https://github.com/weonetec/official.git weone
   ```
   Git opens a browser window to sign in to GitHub the first time you push.

## Every time
1. **Before you start:** `git pull` (gets the other person's changes).
2. Make your changes.
3. **When you finish:**
   ```
   git add -A
   git commit -m "What you changed"
   git pull --rebase
   git push
   ```
4. Check https://weone.tech/staging/. It updates by itself a few minutes after the push.
5. When both of you are happy, publish it to the real site:
   ```
   git push origin staging:main
   ```

If you use Claude Code, open the `weone` folder and ask in plain words: "get the latest", "save and push to staging", "make it live". It reads `CLAUDE.md` and follows these steps.

## Rules
- Tell each other before changing the same page at the same time.
- Never edit WeOne's pages in Hostinger's File Manager: the automatic update stops when it finds such edits.
- Never put passwords or `mail-config.php` in Git.
- Client projects (`weone.tech/project/...`) are not in this repository.
