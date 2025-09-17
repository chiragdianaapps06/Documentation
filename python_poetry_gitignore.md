# .gitignore for Python Projects with Poetry

## =========================================
## Python
## =========================================

# Ignore Python bytecode files
__pycache__/
*.py[cod]
*$py.class

# Distribution / packaging
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
*.egg-info/
.installed.cfg
*.egg

# Unit test / coverage reports
htmlcov/
.tox/
.nox/
.coverage
.coverage.*
.cache
nosetests.xml
coverage.xml
*.cover
*.py,cover
.hypothesis/
.pytest_cache/

## =========================================
## Poetry
## =========================================

# Poetry’s virtual environments (if created inside project)
.poetry/
.venv/
venv/
ENV/

# Poetry lock files (keep `poetry.lock` tracked for reproducible builds)
# If you don’t want lock file in repo, uncomment next line:
# poetry.lock

## =========================================
## IDEs & Editors
## =========================================

# Ignore VSCode, PyCharm, Sublime, and other IDE files
.vscode/
.idea/
*.sublime-project
*.sublime-workspace

## =========================================
## OS Files
## =========================================

# macOS
.DS_Store
.AppleDouble
.LSOverride

# Windows
Thumbs.db
ehthumbs.db
Desktop.ini

# Linux
*~

## =========================================
## Logs & Misc
## =========================================

# Ignore log files
*.log
*.pot
*.mo
