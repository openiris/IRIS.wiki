This is IRIS main documentation page. Further documentations are added per-request basis. API javadoc will be included within the source distribution. It is also linked in the [OpenIRIS website](http://openiris.etri.re.kr/).

## Releases

Just see the [Release section of OpenIRIS project on GitHub](https://github.com/bjlee72/IRIS/releases).

## Documentation

Since the first release of the OpenIRIS, there have been couple of big changes. First one is the Xen-based Openflow 1.3.2 support (Xen is the home-made Openflow stack generator), Second one is the introduction of AngularJS to Periscope (Periscope is the Web-based UI of OpenIRIS), and Third one is the introduction of **Loxigen as a replacement of Xen**. 

We think we will no longer support Xen-based 1.3.2 protocol stack in OpenIRIS.

So, the documentation is organized as follows: 'ko' is for Korean readers, 'en' is for English readers. Both documents represent the current status of the `master` branch. The third one is 'deprecated', which is for the **old** Xen-based OpenIRIS.

1. **Getting Started**
    1. Download ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Download-(English)) )
    1. Installation ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Installation-(English)) | [deprecated](https://github.com/bjlee72/IRIS/wiki/Installation) )
    1. Tutorial 
        0. Installing Mininet ( [ko](https://github.com/bjlee72/IRIS/wiki/Tutorial-101-Installing-Mininet-(Korean)) | en )
        1. Creating network topology with mininet ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Tutorial-101-mininet-(English)) )
        2. Basic Openflow-based network failover ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Tutorial-101-network-failover-(English)) ) 
        3. Built-in Firewall usage ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Tutorial-101-built-in-firewall-(English)) )
        4. Using StaticFlowEntryManager ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Tutorial-101-using-staticflowentrymanager-(English)) )


2. **Programming Guide**
    2. Controller Programming Guide ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Controller-Programming-Guide-(English)) | [deprecated](https://github.com/bjlee72/IRIS/wiki/Controller-Programming-Guide) )
    3. Module Programming Guide ( ko | [en](https://github.com/bjlee72/IRIS/wiki/Module-Programming-Guide-(English)) | [deprecated](https://github.com/bjlee72/IRIS/wiki/Module-Programming-Guide) )
    4. REST API Programming Guide ( ko | [en](https://github.com/bjlee72/IRIS/wiki/REST-API-Programming-Guide) )
    5. MongoDB Programming Guide ( ko | [en](https://github.com/bjlee72/IRIS/wiki/MongoDB-Programming-Guide) )
    6. OpenIRIS REST API list ( ko | [en](https://github.com/bjlee72/IRIS/wiki/REST-API-List-(English)) )
    7. How to define Vendor-specific Messages ( ko | [en](https://github.com/bjlee72/IRIS/wiki/How-to-define-vendor--specific-messages-(English)) )

6. [**IRIS UI**](https://github.com/bjlee72/IRIS/wiki/IRIS-UI)
    1. IRIS UI Programming ( ko | [en](https://github.com/bjlee72/IRIS/wiki/IRIS-UI-Programming-With-AngularJS) | [deprecated](https://github.com/bjlee72/IRIS/wiki/IRIS-UI-Programming) )

7. Demos
    1. [OFMNetFailover module demo](https://github.com/bjlee72/IRIS/wiki/Tutorial-101-network-failover-(English)#demo-video)


7. **FAQ (BRAND NEW!)**
    1. [How to migrate the ongoing OpenIRIS-based projects to the latest version of OpenIRIS?](https://github.com/bjlee72/IRIS/wiki/How-to-migrate-the-ongoing-OpenIRIS--based-projects-to-the-latest-version-of-OpenIRIS%3F-(English))
    1. [What does each bundled controller instance do?](https://github.com/bjlee72/IRIS/wiki/What-does-each-bundled-controller-instance-do%3F-(English))


7. **FAQ (~25/Feb/2014)**
    1. [Why device manager save devices which have no attachment points?](http://github.com/bjlee72/IRIS/wiki/Why-Device-Manager-has-devices-which-have-no-attachment-points)
    2. [Firewall module drops every new flow since a flow is dropped by a firewall rule]
(http://github.com/bjlee72/IRIS/wiki/Firewall-module-drops-every-new-flow-since-a-flow-is-dropped-by-a-firewall-rule)
    3. [Why IRIS CPU usage is high for idle connections to switches?](http://github.com/bjlee72/IRIS/wiki/IRIS-CPU-usage-is-too-high-for-idle-connections-to-switches)

