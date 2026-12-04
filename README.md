# Assignment 01: Student Marks Analysis with a Virtual Environment and NumPy

**Course:** Programming for Artificial Intelligence (Semester-V, BS-CS)  
**Department:** Department of Computer Science - DCK Campus, DHA Suffa University  
**Teacher:** Vishal Kumar  

## Group Members
* **Student 1:** [Muhammad Furqan] ([csd241068])
* **Student 2:** [Shahzeb Ahmed] ([csd241011])

## Setup and Commands

```bash
powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
mkdir pai-a1
cd pai-a1
uv venv
.venv\Scripts\activate
uv pip install numpy pandas matplotlib
uv pip freeze > requirements.txt



