# 🛏️ sommeil_erp — Bedroom Furniture ERP

**`sommeil_erp`** is an ERP system built by a **5-member team** in **Informatique & Intelligence Artificielle** for a **bedroom furniture business** (*beds, nightstands, wardrobes, dressers, mattresses*).

Our goal is to work like a real product/engineering team where **everyone rotates roles** (SCRUM, Docs, UI/UX, Back-end, Database/QA) and uses **free/open-source tools** with strict branch & Pull Request discipline.

---

## 🧭 How Our Tools Work Together

| Tool | Role for the Team | What Lives There |
| :--- | :--- | :--- |
| **Notion (`SOMMEIL-ERP`)** | Shared team hub & living documentation | Pages `00` to `04`: rules, SCRUM roles, business specs, PC setup, DB/API/UI |
| **GitHub (`DarYahya/sommeil-erp`)** | Code repository & free SCRUM board (`ERP_IMOBILI`) | Codebase, branches, Pull Requests, and board (`Backlog` → `À faire` → `En cours` → `En revue` → `Terminé`) |
| **NotebookLM** | Team AI knowledge base | Exported project docs/PDFs so teammates can ask questions and verify rules fast |

---

## 📁 Standard Paths & Local Setup (Identical on All 5 PCs)

* **Project folder:** `C:\xampp\htdocs\sommeil-erp\Sommeil_ERP`
* **XAMPP / phpMyAdmin:** `C:\xampp` — Database name: `sommeil_erp_db` (`http://localhost/phpmyadmin`)
* **Stack:** Laravel (back-end), React (front-end), MySQL (database), VS Code, GitHub

---

## ⛔ Golden Rules (No Mistakes)

1. **Never push directly to `main`:** `main` stays clean and protected. Always work on your own branch (`feat/...`, `fix/...`, or `docs/...`).
2. **Always merge via Pull Request (PR):** Open a PR on GitHub, have a teammate review it, and merge only once approved.
3. **Follow the SCRUM board (`ERP_IMOBILI`):** Move your task card as your work progresses (`À faire` → `En cours` → `En revue` → `Terminé`).
4. **Help each other across skill levels:** Pair up so non-coders and coders both learn the full chain from database to UI.

---

## 🔄 Daily Git Workflow (Branch → Commit → Push → Pull Request)

```bash
# 1. Go to the standard project folder and sync main
cd C:\xampp\htdocs\sommeil-erp\Sommeil_ERP
git checkout main
git pull origin main

# 2. Create and switch to your own branch
git checkout -b feat/prenom-tache

# 3. Make your edits, check status, commit, and push ONLY your branch
git status
git add .
git commit -m "feat: short clear description of your change"
git push -u origin feat/prenom-tache