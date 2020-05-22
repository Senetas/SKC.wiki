Before using the Thales Luna HSM with Senetas Key Orchestrator, the Thales Luna SA client must be installed and configured.

![image](https://user-images.githubusercontent.com/457335/82269989-afc14d00-99b6-11ea-8be8-3d11ffc5dca7.png)  
Install the Safenet Luna SA client  


![image](https://user-images.githubusercontent.com/457335/81996800-580ea300-9691-11ea-9dcf-63175ce6a8ef.png)  
Find the KspConfig utility and run it

![image](https://user-images.githubusercontent.com/457335/81996875-96a45d80-9691-11ea-8ff9-ba4d05106a74.png)  
Register the SafeNetKSP.dll which is located in:

```
c:\windows\system32\SafeNetKSP.dll
```  

![image](https://user-images.githubusercontent.com/457335/81996988-e08d4380-9691-11ea-8536-9f431de46360.png)

![image](https://user-images.githubusercontent.com/457335/81997063-0dd9f180-9692-11ea-9ceb-1f341e2a1cf3.png)  

![image](https://user-images.githubusercontent.com/457335/82270092-fe6ee700-99b6-11ea-9b02-fc92cc0a2354.png)  

### This example assumes that there is already a partition already created called `suredrop` on this HSM


```
c:\Program Files\SafeNet\LunaClient>pscp admin@192.168.20.101:server.pem .
admin@192.168.20.101's password:

server.pem                | 1 kB |   1.1 kB/s | ETA: 00:00:00 | 100%
```  
Copy the HSM certificate to the client


```
c:\Program Files\SafeNet\LunaClient>vtl addServer -n 192.168.20.101 -c server.pem
vtl (64-bit) v10.2.0-111. Copyright (c) 2020 SafeNet. All rights reserved.


New server 192.168.20.101 successfully added to server list.

```  
Register the HSM certificate with the client  


```
c:\Program Files\SafeNet\LunaClient>vtl createcert -n 192.168.1.102
vtl (64-bit) v10.2.0-111. Copyright (c) 2020 SafeNet. All rights reserved.

Private Key created and written to: C:\Program Files\SafeNet\LunaClient\cert\client\192.168.1.102Key.pem
Certificate created and written to: C:\Program Files\SafeNet\LunaClient\cert\client\192.168.1.102.pem
```  
Create a client certificate  


```
c:\Program Files\SafeNet\LunaClient>pscp cert\client\192.168.1.102.pem admin@192.168.20.101:
admin@192.168.20.101's password:

192.168.1.102.pem         | 1 kB |   1.1 kB/s | ETA: 00:00:00 | 100%

```  
Copy the client certificate to the HSM  


```
[hsm-shared-dc3-01] lunash:>client register -client 192.168.1.102 -ip 192.168.1.102


'client register' successful.


Command Result : 0 (Success)
```  
Register the client certificate on the HSM  


```
[hsm-shared-dc3-01] lunash:>service restart ntls

Checking for connected clients before stopping NTLS service:

There are no connected clients.  Proceeding...
Stopping ntls:OK
Starting ntls:OK

Command Result : 0 (Success)

```  
Restart the NTLS service  


```
[hsm-shared-dc3-01] lunash:>client assignPartition -client 192.168.1.102 -partition suredrop


'client assignPartition' successful.


Command Result : 0 (Success)
```  
Assign a partition to the client on the HSM  

```
[hsm-shared-dc3-01] lunash:>client show -client 192.168.1.102


ClientID:     192.168.1.102
IPAddress:    192.168.1.102
HTL Required: no
OTT Expiry:   n/a
Partitions:   "suredrop"


Command Result : 0 (Success)
```  
Confirm that the client is registered correctly  



```
c:\Program Files\SafeNet\LunaClient\CSP>register /library
register (64-bit) v10.2.0-111. Copyright (c) 2020 SafeNet. All rights reserved.

Success registering SOFTWARE\Microsoft\Cryptography\Defaults\Provider\Luna enhanced RSA and AES provider for Microsoft Windows.
Success registering SOFTWARE\Microsoft\Cryptography\Defaults\Provider\Luna Cryptographic Services for Microsoft Windows.
Success registering SOFTWARE\Microsoft\Cryptography\Defaults\Provider\Luna SChannel Cryptographic Services for Microsoft Windows.
```

Register the CSP provider with Windows  



