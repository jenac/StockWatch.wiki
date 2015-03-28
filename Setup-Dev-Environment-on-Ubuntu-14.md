
#AMDX4 U14 Installation

 - Open ssh

```
sudo apt-get install openssh-server
```
-  XFCE4 for RDP
```
sudo apt-get update
sudo apt-get install xfce4
echo xfce4-session >~/.xsession
```
- RDP
```
sudo apt-get install xrdp
```
Start the RDP service
```
sudo service xrdp restart
```
 - Build Essential
```
 sudo apt-get install build-essential
```
 - JDK
```
sudo apt-add-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```
 - Git
```
 sudo apt-get install git
```
 - SmartGit
```
wget http://www.syntevo.com/downloads/smartgit/smartgit-6_5_6.deb
sudo dpkg -i smartgit-6_5_6.deb
``` 
 - MonoDevelop
```
sudo apt-get remove monodevelop
sudo apt-get install git automake gtk-sharp2 gnome-sharp2 mono-xsp4

sudo mozroots --import --machine --sync
sudo certmgr -ssl -m https://go.microsoft.com
sudo certmgr -ssl -m https://nugetgallery.blob.core.windows.net
sudo certmgr -ssl -m https://nuget.org

git clone https://github.com/mono/monodevelop.git
cd monodevelop
./configure --profile=stable
sudo make
sudo make install

sudo mkdir /etc/mono/registry
sudo mkdir /etc/mono/registry/LocalMachine
sudo chmod g+rwx /etc/mono/registry
sudo chmod g+rwx /etc/mono/registry/LocalMachine
```
 - host file jenac.com
```
sudo nano /etc/hosts
```
add following:
```
192.168.1.201		u14.jenac.com
192.168.1.201		git.jenac.com
192.168.1.201   	jenac.com
```

 -Uget
```
sudo add-apt-repository ppa:plushuang-tw/uget-stable
sudo apt-get update
sudo apt-get install uget aria2
```
 - VMWare Player
```
wget http://192.168.1.109:8000/WebShare/Data/VMware-Player-6.0.5-2443746.x86_64.bundle
chmod a+x VMware-Player-6.0.5-2443746.x86_64.bundle
sudo ./VMware-Player-6.0.5-2443746.x86_64.bundle
```
- Amule
```
sudo apt-get install amule
```
 - Sublime Text
```
sudo add-apt-repository ppa:webupd8team/sublime-text-2
sudo apt-get update
sudo apt-get install sublime-text
```
- Google Drive
```
sudo add-apt-repository ppa:thefanclub/grive-tools
sudo apt-get update
sudo apt-get install grive-tools
```
- install nodejs via nvm, refer https://github.com/creationix/nvm
```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.24.0/install.sh | bash
```
then close and open a new terminal.
install nodejs via nvm, choose your version here.
```
nvm install v0.12.0
```
Verify:
```
node -v
npm -v
```
each time before use nodejs
```
nvm use 0.12.0
```
**bower**
```
npm install -g bower
```
- Eclipse and nodeclipse
Download Eclipse and unzip
Install plugin http://www.nodeclipse.org/updates/
Install express
```
npm install -g nodeclipse
npm install -g express-generator
npm install -g express
```
To use eclipse for nodejs project, remember run
```
nvm use *** 
```
first