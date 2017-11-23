Welcome to the demo-open-mobile-network-project wiki!
* Founding member: Intelligent Networking Lab, (*)
* Supported by Prof. Choong Seon Hong
* Addressed by Dr. Le Anh Tuan
* Proposed by Dr. Le Anh Tuan(*) and Dr. Thanzin Oo
* Collaborated members:
> - Algorithm design:  Dr. Thanzin Oo(*)
> - Embedded algorithm: Dr. Le Anh Tuan(*)
> - OpenAirIterface installation: Dr. Le Anh Tuan(*), 
> - SDN controller installation:  Mr. Anselme Ndikumana(*)
> - UE Information measurement implementation:  Mrs. Le Thi Huong Tra(*), Mr.Ho Manh Tai, Dr. Le Anh Tuan
> - User association implementation: Mr.Ho Manh Tai(*), Dr. Le Anh Tuan
> - RB allocation implementation: Mr. Yan Kyaw Tun(*), Mr. Aunas Manzoor, Dr. Le Anh Tuan
> - Communication implementation: Mr. Anupam Kumar Bairagi(*), Dr. Le Anh Tuan

***
** Table of Contents
- Chapter 1. Introduction
- Chapter 2. System setup
   1. System design 

   2. OAI-UE
   3. OAI-eNB 
   4. OAI-EPC
      1. OAI-HSS
      2. OAI-MME
      3. OAI-SPGW
      4. COST-UE
   5. 5G-Empower
- Chapter 3. Embedded Learning Algorithm
   1. Introduction to the algorithm
   2. Communication analysis
   3. UE measurement
   4. User association 
   5. Resource block allocation
***

# Chapter 1. Introduction
# Chapter 2. System setup
## I. System design 
## II. OAI-UE
## III. OAI-eNB 
## IV. OAI-EPC
### 1. OAI-HSS
### 2. OAI-MME
### 3. OAI-SPGW
### 4. COST-UE

#### a. Website to buy SIM card 

- SysmoUSIM-SJS1 SIM + USIM Card (10-pack):

> http://shop.sysmocom.de/products/sysmousim-sjs1

- Card reader: 

> http://shop.sysmocom.de/t/sim-card-related/card-readers

#### Sim card configuration
- Step 1: Read below guidances before go to step 2 

> https://philclaridge.com/how-to-program-a-sysmocom-sjs1-sim-for-use-with-oai/

- Step 2: Install PySim software on Ubuntu machine

  - Install standard tooling:

> `sudo apt-get install pcscd libccid`
> `sudo apt-get install pcsc-tools`

- Step 3: Check SIM card reader and insert the USB card reader (with a new SIM card installed, checking the SIM card is in the correct orientation).

> `pcsc_scan`

- Step 4: Download SIM card programmer code and dependencies
sudo apt-get install ca-certificates

> `sudo apt-get install python-pip`
> `sudo apt-get install swig`
> `sudo apt-get install python-dev`
> `sudo apt-get install libpcsclite-dev` 
> `sudo apt-get install git`


## V. 5G-Empower
# Chapter 3. Embedded Learning Algorithm
## 1. Introduction to the algorithm
## 2. Communication analysis
## 3. UE measurement
## 4. User Association 
## 5. Resource Block Allocation


