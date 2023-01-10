# Welcome to the nagios-plugin-vsp-g350- wiki!
**## DKU status**
`snmpwalk -v 2c -c xxxx iphot .1.3.6.1.4.1.116.5.11.4.1.1.7`
**## DKC status**
`snmpwalk -v 2c -c xxxx iphost .1.3.6.1.4.1.116.5.11.4.1.1.6.1`
**## Information **
snmpwalk -v 2c -c xxxx -On iphost .1.3.6.1 

**## Output:**
./check_hitachi.sh -H host -C xxxxx
OK - [Model : VSP G350, S/N : abcd, Mcode info : "12345"] 
 OK - Status is NORMAL [DKC_HW_PROCESSOR] 
 OK - Status is NORMAL [DKC_HW_CACHE] 
 OK - Status is NORMAL [DKC_HW_POWERSUPPLY] 
 OK - Status is NORMAL [DKC_HW_BATTERY] 
 OK - Status is NORMAL [DKC_HW_FAN] 
 OK - Status is NORMAL [DKC_HW_Shared_Memory] 
 OK - Status is NORMAL [DKC_HW_Enviroment] 
 OK - Status is NORMAL [DKU_HW_POWERSUPPLY] 
 OK - Status is NORMAL [DKU_HW_FAN] 
 OK - Status is NORMAL [DKU_HW_Drive] 
 OK - Status is NORMAL [DKU_HW_Enviroment] 


**## refs:**
https://www.storageinfra.com/hitachi-virtual-storage-platform-vsp-architecture/ 
http://www.oidview.com/mibs/116/HDS9900MIB.html 