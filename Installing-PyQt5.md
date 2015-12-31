# Installing PyQt5

**Note, these instructions are specifically for Linux/OSX*

### 1. Set up a virtualenv (highly recommended)

**Install virtualenv if you haven't already.*
```shell
pip3 install virtualenv
```

Say you want to set up your virtual environment in a directory called "mydir"
```shell
cd /path/to/mydir/
sudo virtualenv --python=python3.4 .
```

From now on, before working on anything python-related for this project, run this command
```shell
source /path/to/mydir/bin/activate
```
first. It will temporarily append the path of this environment's python executable to your system's $PATH variable. After you're done, you may run 
```shell
deactivate
```
to remove it.

### 2. Install Qt5

http://www.qt.io/download-open-source/

Note the path to the Qt directory.

### 3. Download and install Sip

https://riverbankcomputing.com/software/sip/download

After unzipping:

```shell
cd sip-4.xx/
python3 configure.py -d mydir/lib/python3.4/site-packages --arch x86_64
make
sudo make install
sudo make clean
```

### 4. Download and install PyQt5

https://riverbankcomputing.com/software/pyqt/download5

After unzipping:

```shell
cd PyQt-gpl-x.x.x/
python3 configure.py --destdir mydir/lib/python3.4/site-packages --qmake /path/to/Qt/5.5/clang_64/bin/qmake
make
sudo make install
sudo make clean
```


**There may be a chance that the 'make' step failed due to a missing C header, which is most likely the qgeolocation.h file. The solution from the below link seemed to work for me. Basically, just copy the header file from the link the user gives into PyQt-gpl-x.x.x/QtPositioning/, and run the 'make' step again.*

http://stackoverflow.com/questions/33446131/pyqt5-error-during-python3-configure-py-fatal-error-qgeolocation-h-file-no/33453675#33453675

### 5. Test to see that it has installed correctly.

```shell
mydir/bin/python -c "import PyQt5"
```

Nothing should happen. If you get an import exception, it hasn't been installed correctly.

### Other
If you want to install qt5reactor, https://github.com/sunu/qt5reactor
