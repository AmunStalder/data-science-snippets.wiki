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