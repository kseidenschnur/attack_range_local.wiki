## attack_range_local.conf


You might want to check the configuration of your Attack Range environment by having a look at `attack_range_local.conf` in your `attack_range_local` folder.

Edit `attack_range_local.conf` using your favorite editor.

### Splunk login password
The first step would be to set your own password for your splunk login. Check the `[splunk_settings]` stanza and change the password.
This is the password you will need to use to login to the Splunk instance later.

### Your environment
Check out the `[environment]` stanza and configure the machines that you want to be part of your Attack Range.

The virtualized deployment of Attack Range can consist of:

* Splunk Server\
The Splunk Server will always be build and is not optional. Please check `[splunk_server]` stanza for more configuration options.

* `phantom_server = 0`\
Add the Phantom Server by changing the value to 1. Please add your username and password in the `[phantom_server]` stanza to make phantom work.

* `windows_domain_controller = 1`\
The Windows Domain Controller ist activated by default. You would need at least one machine to collect data from and run your simulations on. Please check `[windows_domain_controller]` stanza for more configuration options.

* `windows_server = 0`\
Add the Windows Server by changing the value to 1. This server can be configured to be member of the domain created by Attack Range. Please check the `[windows_server]` stanza for more configuration options.

* `windows_workstation = 0`\
Add the Windows Workstation by changing the value to 1. This server can be configured to be member of the domain created by Attack Range. Please check the `[windows_workstation]` stanza for more configuration options.

* `Kali Machine = 0`\
Add the Kali Machine by changing the value to 1. Please check the `[kali_machine]` stanza for more configuration options.

**Consider the [hardware requirements](Hardware-Requirements) when activating additional machines.**\
**Save your changes! Finally we are ready to build the first range!**

***