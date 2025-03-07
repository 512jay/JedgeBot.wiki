# JedgeBot Contributor's Guide 🚀

Welcome to the **JedgeBot Project!** This guide will help you set up your development environment, follow best coding practices, and contribute effectively to the project.

---

## 📌 **Getting Started**

### ✅ **1. Clone the Repository**
```sh
# Clone the repo
git clone https://github.com/512jay/JedgeBot.git
cd JedgeBot
```

### ✅ **2. Set Up Poetry Environment**
JedgeBot uses **Poetry** for package management. Install dependencies:
```sh
poetry install
```
Activate the virtual environment:
```sh
poetry shell
```
Run the project:
```sh
poetry run python jedgebot/main.py
```

---

## 🏗 **Development Workflow**

### ✅ **1. Branching Strategy**
- **`main`** → Stable production-ready code.
- **`dev`** → Active development branch.
- **Feature branches (`feature/xyz`)** → For individual tasks.

### ✅ **2. Create a New Feature Branch**
```sh
git checkout -b feature/new-strategy
```
After coding, commit changes:
```sh
git add .
git commit -m "Implemented new strategy"
git push origin feature/new-strategy
```
Submit a **Pull Request (PR)** to merge into `dev`.

### ✅ **3. Merging Back to `dev`**
```sh
git checkout dev
git merge feature/new-strategy
git push origin dev
```
Once tested and stable, merge `dev` → `main`.

---

## 🔍 **Code Style & Best Practices**

JedgeBot follows **PEP 8** and enforces clean, readable code.

### ✅ **1. Linting & Formatting**
Ensure your code is formatted before committing:
```sh
black .
flake8
isort .
```
Set up pre-commit hooks to enforce standards:
```sh
poetry add --dev pre-commit
pre-commit install
```

### ✅ **2. Writing Clean Code**
- Use **meaningful variable names**.
- Keep functions **short & modular**.
- Follow **single responsibility principle**.
- Add **docstrings** for all public methods/classes.

Example:
```python
def calculate_risk(exposure: float, volatility: float) -> float:
    """Calculate risk level based on exposure and volatility."""
    return exposure * volatility
```

### ✅ **3. Testing with Pytest**
Run tests before submitting a PR:
```sh
pytest tests/
```
To run a specific test:
```sh
pytest tests/test_order_execution.py
```

---

## 🔄 **GitHub Best Practices**

### ✅ **1. Use Issues & Projects**
- Report bugs and feature requests as **GitHub Issues**.
- Track progress in the **[[GitHub Projects Board](https://github.com/512jay/JedgeBot/projects)](https://github.com/512jay/JedgeBot/projects)**.

### ✅ **2. Write Meaningful Commit Messages**
- ✅ "Added trade logging system"
- ✅ "Refactored order execution module"
- ❌ "Fixed bug"

### ✅ **3. Use `.gitignore`**
Ensure unwanted files are not committed:
```
__pycache__/
.venv/
.env
poetry.lock
```

---

## 🤝 **How to Contribute**

### ✅ **1. Pick a Task**
- Check the **Issues Tab** for open tasks.
- Join discussions in **GitHub Discussions**.

### ✅ **2. Fork & Create a Feature Branch**
```sh
git checkout -b feature/new-feature
```

### ✅ **3. Submit a Pull Request**
- Link relevant issues.
- Add a clear description.
- Ensure tests pass before submission.

---

## 🔥 **Need Help?**
- **Check the Wiki**: [[JedgeBot Wiki](https://github.com/512jay/JedgeBot/wiki)](https://github.com/512jay/JedgeBot/wiki)
- **Ask in Discussions**: [[GitHub Discussions](https://github.com/512jay/JedgeBot/discussions)](https://github.com/512jay/JedgeBot/discussions)
- **Report Bugs**: [[GitHub Issues](https://github.com/512jay/JedgeBot/issues)](https://github.com/512jay/JedgeBot/issues)

We’re excited to have you contribute! 🚀