# PAI Assignment 1 - Student Marks Analysis

## Setup and Commands

```bash
powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
mkdir pai-a1
cd pai-a1
uv venv
.venv\Scripts\activate
uv pip install numpy pandas matplotlib
uv pip freeze > requirements.txt

Why we use Virtual Enviroment?

The virtual environment keeps all the dependencies of a project in a folder. This means that all the packages and their versions are isolated from the rest of the Python projects and the rest of the system. This ensures that the project will work for everyone the same way it works for you. To achieve this, the file requirements.txt is