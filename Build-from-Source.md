_This document describes how to build EonTimer._

* NOTE: This page is a work-in-progress. Please refer to https://github.com/dylmeadows/EonTimer/issues/78 for updates on the status of this page.

## Before You Start
To get the source code you will need [Git](https://help.github.com/en/articles/set-up-git).
### Getting the Source Code
```bash
git clone git@github.com:dylmeadows/EonTimer.git
cd EonTimer
```

## Building the Source Code
### Windows
* Required Dependencies
  * [Qt](https://www.qt.io/download)
  * [SFML](https://www.sfml-dev.org/download/sfml/2.5.1/)
  * [Python3](https://www.python.org/downloads/windows/) and [qtsass](https://github.com/spyder-ide/qtsass)
  * [Build Tools for Visual Studio](https://visualstudio.microsoft.com/downloads/)
* Building from Source
```bat
   python3 -m qtsass -o resources/styles resources/styles
   mkdir build && cd build
   cmake .. -DCMAKE_BUILD_TYPE=Release
   jom -j %NUMBER_OF_PROCESSORS%
```

### macOS
_macOS builds require [homebrew](https://brew.sh/)._
* Installing Dependencies
```bash
brew update
brew install qt5 sfml
brew link --force qt5
```
* Building from Source
```bash
python3 -m qtsass -o resources/styles resources/styles
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j $(sysctl -n hw.physicalcpu)
```

### Linux
_Linux builds are made using Ubuntu 18.x_
* Installing Dependencies
```bash
sudo add-apt-repository ppa:beineri/opt-qt-5.14.1-bionic
sudo apt-get update
sudo apt-get -y install build-essential cmake qt514base qt514svg qt514tools libgl1-mesa-dev libsfml-dev python3-pip
source /opt/qt5*/bin/qt5*-env.sh
```
* Building from Source
```bash
python3 -m qtsass -o resources/styles resources/styles
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j $(nproc)
```
