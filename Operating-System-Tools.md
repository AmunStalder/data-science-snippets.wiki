# Navigating the OS
## Changing directory, Making directory, deleting directories and Files
### Bash
```bash
cd path
mkdir foldername
rm -r foldername
git rm filename
rm filename
```
### Python
```python
os.chdir('path')
os.makedirs('path/foldername', exist_ok=True)
os.remove('file')
```
### R
```r
setwd('path')
dir.create("foldername")
unlink("foldername", recursive = TRUE)
file.remove("filename")
```
## Writing a clickable Execution file
### Windows
```powershell
@echo off

REM Set the path to your virtual environment (modify this)
set venv_path=venv

REM Activate the virtual environment
call %venv_path%\Scripts\activate

cd 02_script

REM Run the Python script
python yout_script.py

REM Deactivate the virtual environment (optional)
call %venv_path%\Scripts\deactivate
```
### Bash
```bash
#!/bin/bash

script_dir=$(dirname "$0")
cd "$script_dir"
cd 02_script
python your_script.py
```