# Contributing to TARTARUS

Welcome! TARTARUS is part of **OpenCode '26** (13 Dec 2026 – 17 Jan 2027), run by GeekHaven, IIIT Allahabad.
Please read this page fully before you claim an issue or open a pull request (PR).

---

## 1. Before you start

- Register for OpenCode '26 on **events.geekhaven.in** using the same GitHub account you will contribute from.
- Join the **#tartarus** channel on the OpenCode Discord. Claim words, announcements and help are posted there.
- Read [AI_POLICY.md](AI_POLICY.md). You may use AI tools, but you **must understand and be able to explain** every line you submit. Code you can't explain gets **0 points**.
- Read [SECURITY.md](SECURITY.md) for the safety rules of this project.

## 2. Issue types

| Type | How it works |
|------|--------------|
| **First-come** | Comment `/claim <word>` on the issue. The word is posted **only** on Discord. A mentor checks your OpenCode issue limit with GeekBot (`/info`) and assigns you. You get **48 hours** from assignment to open a PR. Max **1** first-come issue per person in this repo, and the OpenCode-wide limit applies. If time runs out, the issue is released and you cannot claim it again. Use `/unclaim` if you can't continue. |
| **Open-for-all** | No claim needed. Anyone can open a PR. Every correct PR gets points. |
| **Competitive** | No claim needed. Everyone can submit before the deadline in the issue title. Only the best PR gets the points. |

Points per issue: **10** (beginner), **20** (easy), **30** (intermediate), **40** (advanced), **50** (expert).

## 3. Step-by-step workflow

```bash
# One-time setup
# 1. Click "Fork" on GitHub, then:
git clone https://github.com/<your-username>/Tartarus.git
cd Tartarus
git remote add upstream https://github.com/opencodeiiita/Tartarus.git

# For every issue
git checkout main
git pull upstream main
git checkout -b <issue-number>-<short-name>      # e.g. 11-secure-upload

# ... make your changes, commit small and often ...
git add .
git commit -m "feat(api): add file size check"

git push origin <issue-number>-<short-name>
# Then open GitHub and click "Compare & pull request"
```

## 4. Pull request rules (very important)

1. **The first line of your PR description must be** `Issue: #<number>`. Without it the leaderboard bot will **not** count your points.
2. The second line should be `Closes #<number>`.
3. Fill in **every section** of the PR template, including the **AI usage** section (be honest) and the **explain-back** part in your own words.
4. One issue = one PR. Change only the files related to your issue.
5. If the mentor asks for changes, **update the same PR** (push to the same branch). Do not open a new PR.
6. 30-point PRs: answer the mentor's follow-up question in a comment within 24 hours.
7. 40/50-point PRs and competitive winners: be ready for a short (5–10 min) Discord call to explain your code.

## 5. If your branch has merge conflicts

The mentor may ask you to update your branch:

```bash
git fetch upstream
git rebase upstream/main
# fix any conflicts, then:
git add <fixed-file>
git rebase --continue
git push --force-with-lease
```

You can also click **"Update branch"** on the PR page when GitHub offers it.

## 6. Commit message style

| Prefix | Use for |
|--------|---------|
| `feat:` | a new feature |
| `fix:` | a bug fix |
| `docs:` | documentation only |
| `test:` | adding or fixing tests |
| `chore:` | setup, config, tooling |

Example: `feat(frontend): add drag-and-drop upload zone`

## 7. Never commit

- `.env` files, passwords, API keys or tokens
- `node_modules/`, virtual environments, build output
- uploaded test images other than your own original samples
- real malware or copyrighted images

## 8. Getting help

- Ask in the **#tartarus** Discord channel, not in DMs, so everyone benefits.
- Mentors will guide you, but they will not solve the issue for you.
- Be respectful. Arguing with mentors or spamming can lead to point deductions or a ban (OpenCode rulebook).

Happy hacking, and welcome to the abyss. 🔍
