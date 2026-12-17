# 🛏️ sommeil_erp — Bedroom Furniture ERP

This folder (`Sommeil_ERP`) holds the **sommeil_erp** project for a **bedroom furniture business** (beds, nightstands, wardrobes, dressers, mattresses), built by a **5-member team** in **Informatique & Intelligence Artificielle**.

## How We Work Together
* **Notion (`SOMMEIL-ERP`):** Shared team documentation (`00` to `04`), rules, SCRUM roles, setup guide, and database/API/UI specs.
* **GitHub (`DarYahya/sommeil-erp` + `ERP_IMOBILI`):** Free SCRUM board (`Backlog` -> `À faire` -> `En cours` -> `En revue` -> `Terminé`) and code/doc changes via branches and **Pull Requests**.
* **NotebookLM:** AI knowledge base loaded with exported PDF/text docs from Notion so team members can ask questions and stay aligned.

## Rules & Standard Path
* **Never push directly to `main`:** Always work on a branch (`feat/...`, `fix/...`, `docs/...`) and merge through a Pull Request.
* **Project path:** `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP` (MySQL database in phpMyAdmin: `sommeil_erp_db`).

## Daily Git Commands
```bash
git checkout main
git pull origin main
git checkout -b feat/prenom-tache
git status
git add .
git commit -m "feat: describe your change"
git push -u origin feat/prenom-tache

Your project is currently at `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP`, and `DarYahya/sommeil-erp` already has an initial commit on `main` from earlier. Because `main` already exists remotely and your team rule forbids pushing directly to `main`, the safest first-time connection is to link `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP` to `origin`, pull `main` so your local history matches GitHub, add your `README.md`, and push your project on a feature/docs branch (`feat/yahya-initial-sommeil-erp`) to open a Pull Request.

1. **Set your Git identity and initialize the project folder:** 2 min.
Open Command Prompt or PowerShell in `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP`, set your Git user name and email if not already configured on this PC, and initialize Git:

```bash
cd C:\xampp\htdocs\sommeil-erp\Sommeil_ERP
git config user.name "Yahya Darhmaoui"
git config user.email "votre-email@exemple.com"
git init -b main

```

*Verification:* `git status` reports `On branch main` with no errors.


2. **Connect to DarYahya/sommeil-erp and sync main:** 2 min.
Add the GitHub remote as `origin` and fetch/merge `main` so local `main` aligns with the remote repository (`--allow-unrelated-histories` is only needed once if local `main` and remote `main` have separate initial commits):

```bash
git remote add origin https://github.com/DarYahya/sommeil-erp.git
git fetch origin
git pull origin main --allow-unrelated-histories

```

*Verification:* `git remote -v` shows `origin` pointing to `[https://github.com/DarYahya/sommeil-erp.git](https://github.com/DarYahya/sommeil-erp.git)`, and `git status` shows `main` up to date with `origin/main`.


3. **Switch to a new branch and create README.md:** 3 min.
Create your branch so your work does not get pushed directly to `main`, then create `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP\README.md` with your onboarding notes for Notion, GitHub, and NotebookLM:

```bash
git checkout -b feat/yahya-initial-sommeil-erp

```

*Verification:* `git branch` displays an asterisk (`*`) next to `feat/yahya-initial-sommeil-erp`.


4. **Check ignored files, commit, and push only your branch:** 3 min.
Inspect what will be committed (make sure sensitive files like `.env` or giant `vendor`/`node_modules` folders are ignored via `.gitignore` if applicable), stage your files and `README.md`, commit, and push your branch:

```bash
git status
git add .
git commit -m "feat: add Sommeil_ERP project files and team README"
git push -u origin feat/yahya-initial-sommeil-erp

```

*Verification:* The terminal reports a new branch pushed to `[https://github.com/DarYahya/sommeil-erp](https://github.com/DarYahya/sommeil-erp)`, and `git branch` still shows you on `feat/yahya-initial-sommeil-erp` rather than `main`.


5. **Open a Pull Request on GitHub and merge into main:** 2 min.
Open `[https://github.com/DarYahya/sommeil-erp](https://github.com/DarYahya/sommeil-erp)` in your browser, click **Compare & pull request** for `feat/yahya-initial-sommeil-erp`, have a teammate review if needed, and merge it into `main`. Then sync your local `main`:

```bash
git checkout main
git pull origin main

```

*Verification:* Your files and `README.md` appear on the `main` branch on GitHub, and your linked task card on `ERP_IMOBILI` can move to `Terminé`.


### Starter `README.md` for `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP\README.md`

```markdown
# 🛏️ sommeil_erp — Bedroom Furniture ERP

This folder (`Sommeil_ERP`) holds the **sommeil_erp** project for a **bedroom furniture business** (beds, nightstands, wardrobes, dressers, mattresses), built by a **5-member team** in **Informatique & Intelligence Artificielle**.

## How We Work Together
* **Notion (`SOMMEIL-ERP`):** Shared team documentation (`00` to `04`), rules, SCRUM roles, setup guide, and database/API/UI specs.
* **GitHub (`DarYahya/sommeil-erp` + `ERP_IMOBILI`):** Free SCRUM board (`Backlog` -> `À faire` -> `En cours` -> `En revue` -> `Terminé`) and code/doc changes via branches and **Pull Requests**.
* **NotebookLM:** AI knowledge base loaded with exported PDF/text docs from Notion so team members can ask questions and stay aligned.

## Rules & Standard Path
* **Never push directly to `main`:** Always work on a branch (`feat/...`, `fix/...`, `docs/...`) and merge through a Pull Request.
* **Project path:** `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP` (MySQL database in phpMyAdmin: `sommeil_erp_db`).

## Daily Git Commands
```bash
git checkout main
git pull origin main
git checkout -b feat/prenom-tache
git status
git add .
git commit -m "feat: describe your change"
git push -u origin feat/prenom-tache

```

```

<Callout title="Watch Out for Large or Sensitive Folders Before git add ." type="warning">
  If `Sommeil_ERP` already contains `vendor/`, `node_modules/`, or `.env`, committing them directly can push thousands of files or local credentials to GitHub. Check `git status` carefully before `git commit` and add a `.gitignore` file for build/dependency/environment files if needed.
</Callout>

<ElicitationsGroup message="If you run into issues or want the next step:">
  <Elicitation label="Git rejected or unrelated histories error" query="Git gave me an error about unrelated histories or rejected push when connecting Sommeil_ERP. How do I fix it?"/>
  <Elicitation label="Create a .gitignore for Laravel/React" query="Give me a .gitignore file for Sommeil_ERP so vendor, node_modules, and .env are not pushed to GitHub."/>
  <Elicitation label="Generate the 3 NotebookLM PDFs" query="Write out the full text of the 3 reference documents for sommeil_erp so I can save them as PDFs for NotebookLM."/>
</ElicitationsGroup>

```