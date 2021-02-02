## Hardware Requirements

Attack Range will start a various number of virtual machines (depending on your configuration).
It will have at least two machines in default configuration with following specs:
* Splunk Server
> CPU's = 4\
> Memory = 6 GB
* Windows Domain Controller
> CPU's = 1\
> Memory = 2 GB

Considering the default configuration of attack range, you should have at least **8 GB of free memory** and at least **4 CPU's available**.\
Please be aware that building an Attack Range might end up with an error if the needed ressources are not available on your host machine.

Here is a list of all other default specs of available machines inlcuded in Attack Range:
* Windows Server
> CPU's = 1\
> Memory = 2 GB
* Windows 10 Client
> CPU's = 1\
> Memory = 2 GB
* Splunk Phantom
> CPU's = 4\
> Memory = 4 GB
* Kali Linux
> CPU's = 2\
> Memory = 2 GB

All of these specs can be customized in `attack_range_local.conf` which will be explained in more detail when we build our first range. But first we need to take care of some other things. Installation on:\
\
**[Ubuntu](Ubuntu)**\
\
**[MacOS](MacOS)**\
\
**[Windows](Windows (WSL))**