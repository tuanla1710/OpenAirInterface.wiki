- Written by ...

In this session, we are going to install Empower-OpenAirInterface, Install 5G-Empower, and Set up the VBS 

#### 1. Install Empower-OpenAirInterface 

This software will be installed on the eNB side

See: https://github.com/5g-empower/empower-openairinterface

Before downloading the code, please follow the instructions below:

- Ubuntu 14.04 LTS (32-bit or 64-bit) 
- Kernel setup https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup
- Disable C-states from BIOS (or from GRUB)
- Disable CPU frequency scaling
- Install low-latency kernel

empower-openairinterface requires protocol (libemproto) and agent (libemagent) library of EmPOWER eNB Agent to be installed before compiling.



