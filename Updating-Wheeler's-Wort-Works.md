# Windows
The Windows build automatically updates all files bar `main.py` so `.exe` updates are pushed less frequently. Occasionally a new update is available in `.exe` format due to large changes in the `main.py` file.

# Linux (Debian/Ubuntu)
On Debian/Ubuntu if you have installed the latest `.deb` package you can update your current build with the following commands:

**Update all files bar `main.py` and `update.py`:**
```
sudo wheelers-wort-works --update
```
**Stream `update.py` from the github page (updates all files bar `main.py`):**
```
sudo wheelers-wort-works --coreupdate
```
**Save `update.py` from the github page (updates all files bar `main.py`):**
```
sudo wheelers-wort-works --coreupdate save
```
# Source
If you cloned this repository with `git clone https://github.com/jimbob88/wheelers-wort-works.git`, then whenever an update is pushed you can simply run the command `git pull` to grab the latest edition

Otherwise if you downloaded the repo as a zip you can run the following commands:

**Update all files bar `main.py` and `update.py`:**
```
wheelers-wort-works --update
```
**Stream `update.py` from the github page (updates all files bar `main.py`):**
```
wheelers-wort-works --coreupdate
```
**Save `update.py` from the github page (updates all files bar `main.py`):**
```
wheelers-wort-works --coreupdate save
```
 