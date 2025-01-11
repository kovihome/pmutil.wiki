# Detailed Installation Guide for External Applications

## FITSH
FITSH minimal version is 0.9.2.

**Install with package manager:**
```bash
sudo apt-get install fitsh
```

**Download source and install from [FITSH website](https://fitsh.net/):**
```bash
wget https://fitsh.net/download/fitsh/fitsh-0.9.4.tar.gz
tar xzfv fitsh-0.9.4.tar.gz
cd fitsh-0.9.4/
./configure
make
sudo make install
```

## Astrometry.net
Astrometry.net minimal version is 0.81.

⚠️ Don't install astrometry.net from system's package manager because its version is too old.

**Install the latest version from source:**
```bash
wget http://astrometry.net/downloads/astrometry.net-latest.tar.gztar 
tar xvzf astrometry.net-latest.tar.gz
cd astrometry.net-0.81

sudo apt-get install libcairo2-dev libnetpbm10-dev netpbm \
  libpng2-dev libjpeg-dev python-numpy \
  python-pyfits python-dev zlib1g-dev \
  libbz2-dev swig libcfitsio-dev
	
make
make py
make extra
sudo make install

export PATH="$PATH:/usr/local/astrometry/bin"
```

Astrometry.net works faster if their astrometry files are on the local drive.

**Downloading astrometry files for moderate field of view:**
```bash
mkdir /usr/share/astrometry
cd /usr/share/astrometry
for j in {0..47} ; do printf -v fi "%02g" $j ; wget http://data.astrometry.net/4200/index-4203-$fi.fits ; done
for j in {0..47} ; do printf -v fi "%02g" $j ; wget http://data.astrometry.net/4200/index-4204-$fi.fits ; done
for j in {0..11} ; do printf -v fi "%02g" $j ; wget http://data.astrometry.net/4200/index-4205-$fi.fits ; done
for j in {0..11} ; do printf -v fi "%02g" $j ; wget http://data.astrometry.net/4200/index-4206-$fi.fits ; done
for j in {0..11} ; do printf -v fi "%02g" $j ; wget http://data.astrometry.net/4200/index-4207-$fi.fits ; done
wget http://data.astrometry.net/4200/index-4208.fits
wget http://data.astrometry.net/4200/index-4209.fits
```

**Downloading astrometry files for moderate field of view:**

![Static Badge](https://img.shields.io/badge/TBD-red)

## Source Extractor
Source Extractor (aka SExtractor) minimal version is 2.19.5.

**Install with system's package manager:**
```bash
sudo apt.get install sextractor
```
⚠️ The SExtractor application's name was changed to source-extractor at the version 2.25.0. If You install newer version then 2.25.9, 
You have to execute this command too:
```bash
alias sextractor=source-extractor
```

**Install latest version using the instructions from [SExtractor website](https://www.astromatic.net/software/sextractor):**
```bash
git clone https://github.com/astromatic/sextractor.git
cd sextractor
./configure
make
sudo make install
```
## ExifTool
ExifTool minimal version is 10.82.

**Install with system's package manager:**
```bash
sudo apt-get install exiftool
```

## Python packages
pmutil requires python minimal version 3.8.

**Install required python packages with pip command:** 
```bash
pip3 install astropy,astroquery,matplotlib,numpy,photutils,Pillow,rawpy,regions,scipy,xmltodict
```
⚠️ In some cases astroquery can fail with this error message:
```
ModuleNotFoundError: No module named 'keyring.util.escape'
```
To resolve this problem You have to upgrade python keyring with this command:
```bash
pip3 install --upgrade keyrings.alt
```
