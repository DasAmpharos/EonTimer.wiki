_This document describes how to build EonTimer._

* NOTE: This page is a work-in-progress. Please refer to https://github.com/DasAmpharos/EonTimer/issues/78 for updates on the status of this page.

## Before You Start
To get the source code you will need [Git](https://help.github.com/en/articles/set-up-git).
### Getting the Source Code
```bash
git clone git@github.com:DasAmpharos/EonTimer.git
cd EonTimer
```

## Building the Source Code
### Windows
* Required Dependencies
  * [Python3](https://www.python.org/downloads/windows)
* Building from Source
```bat
   pip3 install -r requirements.txt
   pyinstaller EonTimer.spec
```

### macOS
_macOS builds require [homebrew](https://brew.sh/)._
* Installing Dependencies
```bash
brew update
brew install python3
```
* Building from Source
```bash
pip3 install -r requirements.txt
pyinstaller EonTimer.spec
```

### Linux
* WIP
