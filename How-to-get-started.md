### What do I need to get Attack Range running?

The simple answer is... hardware resssources and a little bit of time. Attack Range is leveraging Virtual Box to build your Attack Range environment. Therefore the first question would be: Is Attack Range Local the right choice?\
Right now your are looking at the Attack Range Local project. There are other options available in case you don't have enough ressoúrces available. Here is an overview:

- **Cloud** using terraform and AWS or Azure, see [attack_range](https://github.com/splunk/attack_range)
- **Cloud-Only** see [attack_range_cloud](https://github.com/splunk/attack_range_cloud/)

**Where to run your Attack Range wisely to choose you have!**


Please consider following when running Attack Range Local:

**AV Scanner**
* Be aware that it might happen that your local AV Scanner is taking action on files part of Attack Range. It might be a good choice to use a virtual machine it self to host Attack Range.

**Virtual Machine**
* Make sure you have Virtualization of Intel VT/AMD-V activated in your VM settings and assigned enough ressources.


***


As for now Attack Range was tested on following operation systems for installation:

Ubuntu Desktop 18.04.1\
MacOS Catalina\
Windows 10 Build 1909

Check out the [hardware requirements](Hardware-Requirements) before you start building your first range!