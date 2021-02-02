### Tested on MacOS Catalina

### Prerequisite:
1.  Download `curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py` and install pip `python get-pip.py`
2.  Clone project and cd into the project dir `git clone https://github.com/splunk/attack_range_local && cd attack_range_local`
3.  Create virtualenv and install requirements `pip install virtualenv && virtualenv -p python3 venv && source venv/bin/activate && pip install -r requirements.txt`
4. Install additional ansible module `ansible-galaxy collection install community.windows`
5. Install brew `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Vagrant configuration
1. `brew cask install virtualbox` if you don't already have virtual box installed on OSX, otherwise see their [Installation instructions](https://www.virtualbox.org/wiki/Downloads).
2. `brew cask install vagrant` install Vagrant CLI on OSX, otherwise see: [Vagrant Guide](https://www.vagrantup.com/downloads.html)

### Attack Range is now installed! You may want to... [Build your first Attack Range](Build-my-first-Attack-Range) ?
