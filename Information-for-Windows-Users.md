# Setting up MakeFile for Windows

Go through in order, pasting entire list into the appropriate terminal. 


## 1. Setup Installation Tools

### Run PowerShell as **Administrator**

##### Install Chocolatey (if not already installed)

```Powershell (Admin)
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```


##### Install required tools

```Powershell (Admin)
choco install -y python wsl2
```

### Run WSL in project directory 

(Optional) If WSL not working properly, reinstall

```bash
wsl -l -v
wsl --unregister Ubuntu	    # Replace with full Ubuntu name (Ubuntu / Ubuntu + version number)
wsl --update
wsl --install Ubuntu
```

##### Install dependencies in WSL

```bash
sudo apt-get update
sudo apt-get install -y xvfb imagemagick graphviz texlive texlive-fonts-extra latexmk librsvg2-bin wget make pip
```

## 2. Setup for FreeCAD Installation

### Download FreeCAD App Image

##### Image only, do not pip/sudo apt install FreeCAD

```bash
cd ~
wget -O FreeCAD.AppImage https://github.com/FreeCAD/FreeCAD-Bundle/releases/download/1.0.0/FreeCAD\_1.0.0-conda-Linux-x86\_64-py311.AppImage
chmod +x FreeCAD.AppImage
```


##### Extract App Image (Will take a while, no progress bar or message)

```bash
./FreeCAD.AppImage --appimage-extract
```


##### Add to PATH (Environment variable)

```bash
export PATH=$PWD:$PATH
```


### Python dependencies


##### Install libraries

```bash
./squashfs-root/usr/bin/python -m pip install shipshape==0.9.0
exit
```

``` bash
wsl
pip install -r requirements.txt --break-system-packages
```


#### Create freecad-python \& freecadmd wrapper

Note: { << 'EOF' } Stop adding to file when EOF is sent

##### Redirect installation in /usr/bin instead of /mnt/

```bash
CURRENT_DIR=$(pwd)
```


##### Create freecadcmd with absolute path

```bash
sudo tee /usr/local/bin/freecadcmd > /dev/null << 'EOF'
#!/bin/bash
BASE="$HOME/squashfs-root/usr/bin"
xvfb-run -a "$BASE/freecadcmd" --console "$@"
EOF

sudo chmod +x /usr/local/bin/freecadcmd
```


##### Create freecad-python with absolute path

```bash
sudo bash -c "cat > /usr/local/bin/freecad-python" << EOF
#!/bin/bash
export FREECAD_USER_HOME=/tmp/freecad
export LD_LIBRARY_PATH=${CURRENT_DIR}/squashfs-root/usr/lib:\$LD_LIBRARY_PATH
export PYTHONPATH=${CURRENT_DIR}/squashfs-root/usr/lib:${CURRENT_DIR}/squashfs-root/usr/Mod:\$PYTHONPATH
mkdir -p \$FREECAD_USER_HOME
xvfb-run -a ${CURRENT_DIR}/squashfs-root/usr/bin/python "\$@"
EOF
sudo chmod +x /usr/local/bin/freecad-python
```


## 3. Setup PySpice for Electrical Simulator

### Install ngspice (Version 39)

#### Do not install the latest version as PySpice v1.5 will not run with ngspice v42 (as of 10 Feb 2026)

Downgraded to ngspice v39. Only installation from git works.

Warning of unsupported version will appear but will function normally.


```bash
sudo apt remove -y ngspice
sudo apt-get install -y libtool autoconf automake libreadline-dev bison flex libx11-dev libxaw7-dev libfftw3-dev
git clone https://git.code.sf.net/p/ngspice/ngspice /tmp/ngspice-code
cd /tmp/ngspice-code
git checkout ngspice-39
./autogen.sh
./configure --prefix=/usr/local --with-ngshared --enable-xspice --disable-debug
make -j$(nproc)
sudo make install
rm -rf /tmp/ngspice-code
```

#### Install PySpice

Requires pip (in wsl) to install. PySpice is not available in Ubuntu.

```bash
cd ~
pip uninstall PySpice -y --break-system-packages
pip install PySpice --break-system-packages
[ -f "/usr/local/lib/libngspice.so" ] && echo "NgSpice successfully found in /usr/local/lib"
sudo ln -sf /usr/local/lib/libngspice.so.0 /usr/local/lib/libngspice.so
echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/ngspice.conf
sudo ldconfig
```


## 4. Begin running make file

In project directory (If not, cd into directory or exit and wsl again)

Use "make help" to see all avaliable functions


```bash
make required-all
make sync-docs
```


## 5. Running Jeklly Website Locally

### Run in powershell (Not wsl)

```bash 
choco install ruby
```

Restart your computer before proceeding

```bash 
ridk install
```

Install all 3 options (base installation, update and dev toolkit)

```bash
bundle install
bundle exec jekyll serve
```

Open ```http://127.0.0.1:4000/``` (Or any other website shown in the terminal if port:4000 is in use)
