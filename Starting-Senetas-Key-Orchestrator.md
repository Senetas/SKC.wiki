# Initialize  

To run the Senetas Key Orchestrator (SKC) change directory to the location where it was downloaded and unzipped and run:  
*(In these examples we will show the windows version, however SKC also runs under Unix and MacOS)*  

```
skc.exe
```

This will bring up the interactive menu version.

If this is the first time that SKC has been run then you will be asked to initialize the database.  

![image](https://user-images.githubusercontent.com/457335/82014157-61aeff80-96bf-11ea-9553-188010a98a1e.png)

Enter the admin password [minimum of 10 characters].  

![image](https://user-images.githubusercontent.com/457335/82014290-a89cf500-96bf-11ea-8cf2-307afe21b52b.png)

Enter the database key. (A default randomly generated key is provided for you) This provides the salt for any database encryption tasks.  

![image](https://user-images.githubusercontent.com/457335/82014390-dd10b100-96bf-11ea-9f59-32494c9ac535.png)

Enter the cache size. The more memory the bigger the cache. A cache of 100000 slots will use approximately 1GM of memory.  

![image](https://user-images.githubusercontent.com/457335/82014552-2a8d1e00-96c0-11ea-823b-2c51f27e256e.png)

SKC has been initialized and is now ready to run.

On windows this will create the encrypted database in the `C:\ProgramData\Senetas` directory, in Unix and MacOS it will create the database in the `.\data` directory under the install location.  


 
# Running

Now that SKC has been configured you will need to run SKC as a service.

## MacOS

Under MacOS skc will need to be added as a daemon or added to the crontab as:

```
@reboot /usr/local/bin/skc/skc -s public -d /usr/local/bin/skc  
```

## Unix

Under Unix skc will need to be added as a daemon or added to the crontab as:

```
@reboot /usr/local/bin/skc/skc -s public -d /usr/local/bin/skc  
```

## Windows

Under windows we have automatically added the capability to run skc as a service.

To install the service:

```
skc install -s public
```

To start the service:

```
skc start
```








