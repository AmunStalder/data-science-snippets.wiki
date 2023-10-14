# Venv
Venv is the built in python virtual environment. Go inside your git project and create the venv in the root folder:
```bash
python3.11 -m venv venv
source ./venv/bin/activate
```
Always use a requirements.txt for every package you need:
```bash
echo Django >> requirements.txt
pip install -r requirements.txt
```
