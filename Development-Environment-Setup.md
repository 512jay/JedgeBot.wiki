# JedgeBot Development Environment Setup 🛠️

This guide walks you through setting up a **fully functional development environment** for JedgeBot. By the end, you'll have a complete setup for coding, testing, and contributing.

---

## 📌 **Prerequisites**
Ensure you have the following installed:
- **Python 3.10+** – [[Download Here](https://www.python.org/downloads/)](https://www.python.org/downloads/)
- **Poetry** (Dependency Management) – [[Installation Guide](https://python-poetry.org/docs/#installation)](https://python-poetry.org/docs/#installation)
- **Git** – [[Download Here](https://git-scm.com/downloads)](https://git-scm.com/downloads)
- **A Code Editor** (VS Code recommended)

---

## 📥 **1. Clone the Repository**
```sh
git clone https://github.com/512jay/JedgeBot.git
cd JedgeBot
```

---

## 📦 **2. Set Up Poetry Virtual Environment**
JedgeBot uses **Poetry** to manage dependencies. Install all required packages:
```sh
poetry install
```
Activate the virtual environment:
```sh
poetry shell
```
Verify Poetry is working:
```sh
poetry --version
```

---

## 🏗 **3. Configure Environment Variables**
JedgeBot relies on environment variables for API keys and settings.

### ✅ **Create a `.env` File**
Inside the JedgeBot directory, create a new `.env` file:
```sh
touch .env
```
Edit `.env` and add necessary credentials (example):
```sh
TASTYTRADE_USERNAME=your_username_here
TASTYTRADE_PASSWORD=your_password_here
TASTYTRADE_ENV=live
LOG_TO_CONSOLE=True
BROKER=tastytrade
```

🚀 **Ensure `.env` is included in `.gitignore` to prevent leaks.**

---

## 🔧 **4. Install Pre-Commit Hooks**
To maintain code quality, JedgeBot enforces **PEP 8, linting, and auto-formatting**.
```sh
poetry add --dev pre-commit
pre-commit install
```
Run manually:
```sh
pre-commit run --all-files
```

---

## 🏃 **5. Running JedgeBot**
Start the project with:
```sh
poetry run python jedgebot/main.py
```

To test the installation:
```sh
pytest tests/
```

---

## ✅ **6. Development Best Practices**
- Use **feature branches** (`feature/new-feature`) for changes.
- Format code before committing:
  ```sh
  black .
  isort .
  flake8
  ```
- Keep commits **small & meaningful**.

For a full coding guide, check the **[[JedgeBot Contributor's Guide](https://github.com/512jay/JedgeBot/wiki/Contributors-Guide)](https://github.com/512jay/JedgeBot/wiki/Contributors-Guide)**.

---

## 🔥 **Troubleshooting**
If Poetry fails to create the virtual environment:
```sh
poetry env use python3.10
```
For missing dependencies:
```sh
poetry lock --no-update
poetry install
```

If issues persist, check **GitHub Discussions** or report a bug.

---

## 🌍 **Next Steps**
- Read the **[[JedgeBot README](https://github.com/512jay/JedgeBot)](https://github.com/512jay/JedgeBot)**.
- Start coding & submit a **Pull Request**!

🚀 Happy Coding!