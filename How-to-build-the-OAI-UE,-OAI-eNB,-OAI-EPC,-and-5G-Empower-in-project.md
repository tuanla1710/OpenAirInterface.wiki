Welcome to the demo-open-mobile-network-project wiki!
# 1. Setup OAI-UE 
markdown wraps code blocks in pre-formatted tags to preserve indentation in your code blocks. To create a code block, indent the entire block by at least 4 spaces or one tab. Markdown will strip the extra indentation you’ve added to the code block.
# 2. Setup OAI-eBB 

# 3. Setup OAI-EPC

# 4. Table of Contents

Hardware Requirements
Software Requirements
Running Controller
Configuration Process
Hardware Requirements

One PC running a recent Linux distribution (e.g. Ubuntu 16.10). There are no particular hardware requirements. Any reasonably recent laptop/desktop should be able to run the controller.

Software Requirements

Before installing the packages above you may have to install the Python package manager:

sudo apt install python3-pip
Make sure to installed the Python3 version of the above library. We recommend to use pip to install all python packages, for example:

sudo pip3 install tornado sqlalchemy construct==2.5.2
Running the Controller

Checkout the EmPOWER Controller repository:

git clone https://github.com/5g-empower/empower-runtime.git
The EmPOWER controller must be executed from a central server that can be reached from all WTPs, CPPs, and VBSes. From the main repository enter the controller directory:

cd empower-runtime
create a directory for the database named deploy:

mkdir deploy
and start the controller:

./empower-runtime.py
If all the python dependencies are satisfied you should see an output like this:

INFO:core:Starting EmPOWER Runtime
INFO:core:Loading EmPOWER Runtime defaults
INFO:root:Importing module: empower.restserver.restserver
INFO:root:Importing module: empower.lvnfp.lvnfpserver
INFO:root:Importing module: empower.lvapp.lvappserver
INFO:root:Importing module: empower.vbsp.vbspserver
INFO:root:Importing module: empower.energinoserver.energinoserver
INFO:root:Importing module: empower.lvap_stats.lvap_stats
INFO:root:Importing module: empower.ue_confs.ue_rrc_meas_confs
INFO:root:Importing module: empower.vbs_stats.vbs_rrc_stats
INFO:root:Importing module: empower.events.wtpdown
INFO:root:Importing module: empower.events.wtpup
INFO:root:Importing module: empower.events.lvapleave
INFO:root:Importing module: empower.events.lvapjoin
INFO:root:Importing module: empower.events.uejoin
INFO:root:Importing module: empower.bin_counter.bin_counter
INFO:root:Importing module: empower.wtp_bin_counter.wtp_bin_counter
INFO:root:Importing module: empower.txp_bin_counter.txp_bin_counter
INFO:root:Importing module: empower.cqm_links.cqm_links
INFO:root:Importing module: empower.maps.ucqm
INFO:root:Importing module: empower.maps.ncqm
INFO:root:Importing module: empower.maps.busyness
INFO:root:Importing module: empower.triggers.rssi
INFO:root:Importing module: empower.triggers.summary
INFO:root:Importing module: empower.triggers.busyness
INFO:root:Importing module: empower.events.cppdown
INFO:root:Importing module: empower.events.cppup
INFO:root:Importing module: empower.events.vbsup
INFO:root:Importing module: empower.events.vbsdown
INFO:root:Importing module: empower.events.lvnfjoin
INFO:root:Importing module: empower.events.lvnfleave
INFO:root:Importing module: empower.lvnf_ems.lvnf_get
INFO:root:Importing module: empower.lvnf_ems.lvnf_set
INFO:root:Importing module: empower.lvnf_stats.lvnf_stats
INFO:core:Registering 'empower.restserver.restserver'
INFO:restserver:REST Server available at 8888
INFO:core:Registering 'empower.lvnfp.lvnfpserver'
INFO:core.pnfpserver:LVNF Server available at 4422
INFO:core:Registering 'empower.lvapp.lvappserver'
INFO:core.pnfpserver:LVAP Server available at 4433
INFO:core:Registering 'empower.vbsp.vbspserver'
INFO:core.pnfpserver:VBSP Server available at 2210
INFO:core:Registering 'empower.energinoserver.energinoserver'
INFO:energinoserver:Energino Server available at 5533
INFO:core:Registering 'empower.intentserver.intentserver'
INFO:intentserver:Intent GET /intent/rules
ERROR:intentserver:Intent interface not found
INFO:intentserver:Intent GET /intent/poa
ERROR:intentserver:Intent interface not found
INFO:intentserver:Intent DELETE /intent/rules
ERROR:intentserver:Intent interface not found
INFO:intentserver:Intent DELETE /intent/poa
ERROR:intentserver:Intent interface not found
INFO:intentserver:Intent Server available at 4444
INFO:core:Registering 'empower.lvap_stats.lvap_stats'
INFO:core:Registering 'empower.ue_confs.ue_rrc_meas_confs'
INFO:core:Registering 'empower.vbs_stats.vbs_rrc_stats'
INFO:core:Registering 'empower.events.wtpdown'
INFO:core:Registering 'empower.events.wtpup'
INFO:core:Registering 'empower.events.lvapleave'
INFO:core:Registering 'empower.events.lvapjoin'
INFO:core:Registering 'empower.events.uejoin'
INFO:core:Registering 'empower.events.ueleave'
INFO:core:Registering 'empower.bin_counter.bin_counter'
INFO:core:Registering 'empower.wtp_bin_counter.wtp_bin_counter'
INFO:core:Registering 'empower.txp_bin_counter.txp_bin_counter'
INFO:core:Registering 'empower.cqm_links.cqm_links'
INFO:core:Registering 'empower.maps.ucqm'
INFO:core:Registering 'empower.maps.ncqm'
INFO:core:Registering 'empower.maps.busyness'
INFO:core:Registering 'empower.triggers.rssi'
INFO:core:Registering 'empower.triggers.summary'
INFO:core:Registering 'empower.triggers.busyness'
INFO:core:Registering 'empower.events.cppdown'
INFO:core:Registering 'empower.events.cppup'
INFO:core:Registering 'empower.events.vbsup'
INFO:core:Registering 'empower.events.vbsdown'
INFO:core:Registering 'empower.events.lvnfjoin'
INFO:core:Registering 'empower.events.lvnfleave'
INFO:core:Registering 'empower.lvnf_ems.lvnf_get'
INFO:core:Registering 'empower.lvnf_ems.lvnf_set'
INFO:core:Registering 'empower.lvnf_stats.lvnf_stats'
If some Python package is missing you should install it using either the Python package managed (pip) or your distribution package manager. Make sure to install the Python3 version of the dependencies.

The controller web interface can be reached at: http://127.0.0.1:8888/

Configuration Process

The first time the controller is initialized, three accounts are automatically created:

Username	Password	Type
root	root	Administrator
foo	foo	User
foo	foo	User
The first account has administrator privileges, while the other two are user accounts.

Adding the WTPs/CPPs

Log in as root and click on the WTP tab (WTP stands for Wireless Termination Points and, in the EmPOWER terminology, is the equivalent to a Wireless AP).

You must then specify the MAC addresses of the WTPs that are authorized to connect to this controller. You can find the MAC address by logging into the WTPs using ssh and by using the ifconfig command.

The EmPOWER platform uses the MAC address of the OpenVSwitch bridge (br-ovs) as unique identified for each WTP. Add all your WTPs using this procedure.

Adding a WTP

After all WTPs have been added and if the controller is reachable by the WTPs on the IP address specified in the "/etc/config/empower" then you should see an output like this in the controller terminal:

INFO:lvapp.lvappserver:Incoming connection from ('192.168.0.133', 54476)
INFO:lvapp.lvappserver:Hello from 192.168.0.133 seq 46852
INFO:lvapp.lvappserver:Received caps response from 04:F0:21:09:F9:93
The same procedure applies also for adding CPPs.

Adding the VBSes

Log in as root and click on the VBSes tab (VBS stands for Virtual Base Station and, in the EmPOWER terminology, is the equivalent to an LTE eNodeB).

You must then specify the VBSes identifier in the form of MAC addresses of the VBSes that are authorized to connect to this controller i.e. for example if VBS identifier is 0xe21, then its MAC address will be 00:00:00:00:0E:21.

The place in which you can find the VBS identifier is mobile base station implementation specific, for example in case of OpenAirInterface, its the eNB_ID field in the configuration file. Regardless of the implementation, make sure the parameter used as VBS identifier is unique. Add all your VBSes using this procedure.

After all VBSes have been added and if the controller is reachable by the VBSes then you should see an output like this in the controller terminal:

INFO:core.pnfpserver:Incoming connection from ('127.0.0.1', 50593)
INFO:vbsp.vbspconnection:Hello from 127.0.0.1, VBS 00:00:00:00:0E:21
INFO:vbsp.vbspconnection:Sending eNB config request to VBSP 00:00:00:00:0E:21 (3617)
