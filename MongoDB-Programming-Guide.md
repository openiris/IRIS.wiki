Under-construction!

This document explains how you can access MongoDB using IRIS Storage APIs.
Through this guide, you will be able to learn how to make various IRIS modules and applications with a persistent storage. As you might already know, MongoDB provides Java driver with various powerful APIs as a default. IRIS Storage APIs are very similar to that of MongoDB's Java APIs. However, we tried our best to provide the ease of programming on top of that by hiding some MongoDB specific information. 
Actually, there are two ways to program your modules or applications. First method is to use IRIS Storage Java APIs, and the other method is to use IRIS Storage REST APIs. 

**Java APIs for IRIS Storage**

In most cases, we recommend you to use Java APIs for module programming. You need to understand OFModule and OFModel to develop modules for IRIS controller using the APIs.  
`		this.storageInstance = (OFMStorageManager) getModule(IStorageService.class);`

As above, we get the storage instance with getModule method.

**REST APIs for IRIS Storage**

In most cases, we recommend you to use REST APIs for application programming.  