# Configure an Identity and Access Management (IAM) User  

![image](https://user-images.githubusercontent.com/457335/82016230-ea2f9f00-96c3-11ea-80d1-7c88fc2993c9.png)  

Select the IAM service and select `Users`. Click on the `Add user` button.  

![image](https://user-images.githubusercontent.com/457335/82016335-295df000-96c4-11ea-99a7-cbbf5a93a67e.png)  

Add the user name and select programmatic access only.   

![image](https://user-images.githubusercontent.com/457335/82016427-62966000-96c4-11ea-9e46-78541ac6dcc7.png)  

Do not add any permissions and select `Next`  

![image](https://user-images.githubusercontent.com/457335/82016497-88bc0000-96c4-11ea-96eb-2f0a0a03b919.png)  

Add any tags (Optional) and click `Next`.  

![image](https://user-images.githubusercontent.com/457335/82016589-b0ab6380-96c4-11ea-81e5-c195ffbf5722.png)  

Ignore the warning regarding no user permissions and click on `Create user`.  

![image](https://user-images.githubusercontent.com/457335/82016653-d9335d80-96c4-11ea-8ae6-5448c716c27c.png)  

Make sure you download your security credentials at this step!.  

# Configure a Key Management Service (KSM) key  

![image](https://user-images.githubusercontent.com/457335/82015491-34178580-96c2-11ea-887c-71626790f3e8.png)  

Log into the AWS console and select the Key Management Service (KMS)  
(In this image I already have a key created called `Dev`)  

![image](https://user-images.githubusercontent.com/457335/82015668-a9835600-96c2-11ea-81d4-d70759dcc890.png)  

Create a new key and select the options shown above, then click `Next`.  

![image](https://user-images.githubusercontent.com/457335/82015736-d6d00400-96c2-11ea-9263-731437097a13.png)  

Enter a name for the key and a description, then click `Next`.  

![image](https://user-images.githubusercontent.com/457335/82015853-126ace00-96c3-11ea-833f-b40a84c111f3.png)  

Do not select any users here unless you would like separate administrators to be able to delete this key, click on next.  

![image](https://user-images.githubusercontent.com/457335/82017023-8b6b2500-96c5-11ea-944d-ec47a2000a6d.png)  

Select the previously created user and click `Next`.  


![image](https://user-images.githubusercontent.com/457335/82017188-eac93500-96c5-11ea-9ce6-6c120ddda093.png)  

Click on `Finish`.

![image](https://user-images.githubusercontent.com/457335/82017371-57443400-96c6-11ea-8ee3-344f46233b20.png)  

You should now see your newly created key. Copy the Key ID and save it for later.  
