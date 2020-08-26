# Ubuntu/Debian family

## Prerequisites

In order to use TLPUI, make sure TLP is installed first

  ```
  sudo apt install tlp tlp-rdw
  sudo tlp start
  ```

## Prebuild packages (third party)

These packages are not created by TLPUI author himself, but linuxuprising is a known organisation/website who is also providing many other PPAs.

  ```
  sudo add-apt-repository -y ppa:linuxuprising/apps
  sudo apt update
  sudo apt install tlpui
  ```

## Build and install TLPUI from sources
  
  - Install dependencies
  
  ```
  sudo apt install python3-gi git python3-setuptools python3-stdeb
  ```
  
  - Clone TLPUI and build a .deb package
  
  ```
  git clone https://github.com/d4nj1/TLPUI
  cd TLPUI
  python3 setup.py --command-packages=stdeb.command bdist_deb
  sudo dpkg -i deb_dist/python3-tlpui_*all.deb
  ```
  
  - Run TLPUI from the terminal
  
  ```
  tlpui
  ```