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

#### Website to buy SIM card 

- SysmoUSIM-SJS1 SIM + USIM Card (10-pack):

> http://shop.sysmocom.de/products/sysmousim-sjs1

- Card reader: 

> http://shop.sysmocom.de/t/sim-card-related/card-readers

#### Sim card configuration
Step 1: Read below guidances before go to step 2 

> https://philclaridge.com/how-to-program-a-sysmocom-sjs1-sim-for-use-with-oai/

Step 2: Install PySim software on Ubuntu machine

  - Install standard tooling:

> `sudo apt-get install pcscd libccid`
> `sudo apt-get install pcsc-tools`

Step 3: Check SIM card reader and insert the USB card reader (with a new SIM card installed, checking the SIM card is in the correct orientation).

> `pcsc_scan`

Step 4: Download SIM card programmer code and dependencies
sudo apt-get install ca-certificates

> `sudo apt-get install python-pip`
> `sudo apt-get install swig`
> `sudo apt-get install python-dev`
> `sudo apt-get install libpcsclite-dev` 
> `sudo apt-get install git`

Step 5: Now get the PysCard python library to access SIM cards

> `sudo pip install PysCard`

Step 6: Next clone the Python to program the card to a directory of your choice

> `git clone http://git.osmocom.org/pysim/`

Step 7: Getting data from USIM card provider and HSS system

From USIM provider: https://docs.google.com/spreadsheets/d/1ZM_5uvIsPrGpzv4ktngqEklSaEsxMzZLib978HZc4lc/edit?ts=5a0e32e4#gid=368450097

From HSS database: http://127.0.0.1/phpmyadmin/sql.php?server=1&db=oai_db&table=users&pos=0&token=7809352b16ccfb502ea240a153f00326

- UE informatin from HSS:
> `    
--mcc=208 
--mnc=93 
--imsi=208930100001108 
--opc=c42449363bbad02b66d16bc975d77cc1 
--ki=8baf473f2f8fd09487cccbd7097c6862 `

- UE information from USIM card provider: 
> `--iccid=8988211000000212889 
--pin-adm=37974416 
--acc=0100  `

Step 8: Programming SIM card
> `./pySim-prog.py `

> `--pcsc-device=0 
--type="sysmoUSIM-SJS1" 
--mcc=208 
--mnc=93 
--imsi=208930100001108 --opc=c42449363bbad02b66d16bc975d77cc1 
--ki=8baf473f2f8fd09487cccbd7097c6862 
--iccid=8988211000000212889 
--pin-adm=37974416 
--acc=0100 
--n oai.ipv4`

Step 9: Insert SIM card into smartphone

Step 10: Configure IMEI of the smartphone to HSS database as below link: 
> http://127.0.0.1/phpmyadmin/sql.php?server=1&db=oai_db&table=users&pos=0&token=7809352b16ccfb502ea240a153f00326

#### Smartphone configuration (Galaxy S5)


- You have to create a new APN profile in your smartphone according the one that you will assign to the UE in the HSS database. So you have to go Settings->Mobile network settings->Access Point Names-> Add a new apn.

- Give a name to this apn profile (e.g. eur). At the APN field write the name that exists on the HSS database (e.g. oai.ipv4). At the Bearer field check the option LTE.

- Save the apn profile and then select it.

- Go to the steps to select opeartion band (i.e., LTE band 7, or all. In my test, I choose only band 7): 

- Restart smartphone to get signal from OAI system 


## V. 5G-Empower
# Chapter 3. Embedded Learning Algorithm
## 1. Introduction to the algorithm
## 2. Communication analysis
## 3. UE measurement
## 4. User Association 
## 5. Resource Block Allocation


