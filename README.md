# 🚀 Essential Git Commands for Data Engineering

A quick and practical Git cheat sheet tailored for **Data Engineers, Analysts, and DevOps beginners**.

---

## ⚙️ Configuring Git

Set up your identity (required before commits):

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --list
```

---

## 📥 Clone & Check Status

Clone a repository and view changes:

```bash
git clone https://github.com/username/repo.git
cd repo
git status
```

---

## ➕ Add Changes

Stage files before committing:

```bash
git add file_name        # Add specific file
git add .                # Add all files
```

---

## 💾 Commit Changes

Save your changes locally:

```bash
git commit -m "Added ETL pipeline script"
```

---

## 🚀 Push Changes

Push code to remote repository:

```bash
git push origin main
```

First-time push:

```bash
git push -u origin main
```

---

## 🔄 Pull Changes

Fetch latest updates:

```bash
git pull origin main
```

---

## 🌿 Branching (Best Practice)

Work on features safely:

```bash
git branch                  # List branches
git branch feature-branch   # Create branch
git checkout feature-branch # Switch branch
git checkout -b new-branch  # Create + switch
```

---

## 🔀 Merge Changes

Merge feature branch into main:

```bash
git checkout main
git merge feature-branch
```

---

## 🧹 Undo Changes

```bash
git restore file_name        # Undo changes
git reset HEAD file_name     # Unstage file
git reset --hard HEAD        # Reset everything ⚠️
```

---

## 🔍 View History

```bash
git log
git log --oneline
```

---

## 📂 .gitignore Example (Important for Data Projects)

```bash
*.csv
*.xlsx
*.parquet
.env
__pycache__/
```

---

## 💡 Data Engineering Best Practices

* Use branches for:

  * ETL pipelines
  * Data transformations
  * Experiments

* Write meaningful commit messages:

  * ✅ "Added null handling logic"
  * ❌ "update"

* Avoid pushing large datasets → use `.gitignore`

* Use Git with:

  * Python scripts
  * SQL queries
  * Airflow DAGs
  * Azure Data pipelines

---

## 🛠️ Bonus: Common Fixes

### ❌ Error: origin not found

```bash
git remote -v
git remote add origin https://github.com/username/repo.git
```

---

## ⭐ If this helped you

Give this repo a ⭐ and share with others!

---

### 👤Author
Created by: AnaghaParkhiIncluded
Passionate about Data Engineering, Cloud, and Analytics
## License
