# What Is SKC  

The Senetas Key Orchestrator (SKC) is a REST API configured with a Swagger documentation server and xip (see below).

SKC currently uses basic authorization but has a roadmap to include Microsoft Active Directory and RADIUS authorization.  

SKC is designed to allow the two commands `encrypt` and `decrypt` to be accessible to standard developers for any data in a way that makes sense, is secure, is straight forward and doesn't mean you need a degree in encryption.

SKC supports industry standard encryption providers such as 

# Documentation

To view the Swagger documentation browse to the following location:

```
http://localhost/swagger/v1
```

The documentation at this point is brief however all API endpoints are shown.

# Accessing
The Key Orchestrator has an XIP certificate built in for TLS which can be accessed using the following format:

```
https://127-0-0-1.xip.suredrop.com.au
```

Where 127-0-0-1 can be replaced the IP address where SKC is installed.

For example, if SKC was installed and was accessible at 1.1.1.1, you would be able to access SKC by using the following URL with a correctly validated certificate.

```
https://1-1-1-1.xip.suredrop.com.au
```

For more information on how xip works please refer to:

[XIP Readme](xip.io)  
[NIP Readme](nip.io)  


 