In this document, we explain how to install IRIS on top of your server, desktop, notebook, whatever. 

## download 

you can download the complete source tree by 'download ZIP' or 'clone in desktop'. Whatever method you choose, it's OK. After unpacking the downloaded package, you will always find a Torpedo.jar under the root folder. Just check there is a 'controller' folder, 'lib' folder, 'web' folder under the same directory. You should also check there are two default bundle controller implementations under 'controller's directory with following names. 

* etri.sdn.controller.app.basic.BasicOFController.jar
* etri.sdn.controller.app.simple.SimpleOFController.jar

Before starting the IRIS controller, you should also check the configuration file. Under the root directory, you can easily find the configuration file named 'torpedo.properties'. By opening the file, you can see following codes. 

watcher-num = 2
storage-ip = 129.254.70.105
storage-port = 27017
storage-default-db = mydb
etri.sdn.controller.app.simple.SimpleOFController.instance-num = 6
etri.sdn.controller.app.simple.SimpleOFController.role = MASTER
etri.sdn.controller.app.simple.SimpleOFController.run = true
etri.sdn.controller.app.basic.BasicOFController.instance-num = 6
etri.sdn.controller.app.basic.BasicOFController.role = MASTER
etri.sdn.controller.app.basic.BasicOFController.run = false
