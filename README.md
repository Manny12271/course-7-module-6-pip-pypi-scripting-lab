# Python Automation Lab

## Overview
This lab demonstrates a Python automation tool that:

- Tracks tasks using OOP (`Task`, `User`, `TaskManager`)
- Fetches data from a public API (`requests`)
- Logs all activity to a dated `.txt` file
- Is executable from the command line

---

## Project Structure

lib/
generate_log.py # Main script
Pipfile # Dependencies
Pipfile.lock
testing/
test_generate_log.py
README.md
LICENSE.md
CONTRIBUTING.md

---

## Setup

1. Clone repo and enter folder:

```bash
git clone <your-repo-url>
cd course-7-module-6-pip-pypi-scripting-lab
Activate environment:
pip install pipenv
pipenv install
pipenv shell
Or install requests directly:
pip install requests
Run Script
python lib/generate_log.py
Generates a log file log_YYYYMMDD.txt with:
[✓] Write automation script
[✗] Test API fetch
Fetched Post Title: sunt aut facere repellat provident occaecati excepturi optio reprehenderit
Dependencies
Python 3.13+
requests
pipenv (optional)