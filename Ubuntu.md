
1. Use your favorite editor and create a file called `deploy_attack_range.sh`
2. Copy the following code into it and save it:

### Tested on Ubuntu 18.04.5 LTS Desktop - [Ubuntu 18.04.5 LTS (Official Release Page)](https://releases.ubuntu.com/18.04/)
***

    #!/bin/bash
    sudo apt-get update 
    sudo apt-get install -y python3-dev linux-headers-generic python-dev unzip python-pip vagrant virtualbox virtualbox-dkms python-virtualenv git
    sudo gem install winrm-elevated
    sudo gem install winrm
    git clone https://github.com/splunk/attack_range_local && cd attack_range_local
    virtualenv -p python3 venv
    source venv/bin/activate
    pip install -r requirements.txt
    ansible-galaxy collection install community.windows

### Tested on Ubuntu 18.04.5 LTS Server - [Ubuntu 18.04.5 LTS (Official Release Page)](https://releases.ubuntu.com/18.04/)

***

    #!/bin/bash
    wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
    wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
    sudo add-apt-repository "deb http://download.virtualbox.org/virtualbox/debian bionic contrib"
    sudo apt-get update
    sudo apt-get install -y python3-dev linux-headers-generic python-dev unzip python-pip vagrant virtualbox-5.2 python-virtualenv git
    sudo gem install winrm-elevated
    sudo gem install winrm
    git clone https://github.com/splunk/attack_range_local && cd attack_range_local
    virtualenv -p python3 venv
    source venv/bin/activate
    pip install -r requirements.txt
    ansible-galaxy collection install community.windows


***

3. make the file executable by `chmod +x deploy_attack_range.sh`\
4. execute the script `./deploy_attack_range.sh`

### Attack Range is now installed! You may want to... [Build your first Attack Range](Build-my-first-Attack-Range) ?