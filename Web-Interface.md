Intended to be the main human interface of the machine, it is a web page with an embedded dashboard (grafana) for displaying the machine's state and various experiment data, an embedded terminal (shellinabox) for full control if necessary, and some panels (yet to be determined) for configuration and control of the crystallization process i.e. the experiment. 

 # Usage:
   enter http://\<spinmater-ip-here\> in a browser on your computer.

   for grafana admin portal http://\<spinmater-ip-here\>:3000 

   for shellinabox full screen https://\<spinmater-ip-here\>:4200 

   TODO: Changes made to grafana on http://\<spinmater-ip-here\> (port 80) will not be saved, use admin portal.


 # TODO:

   1. Document current setup (including influxdb, telegraf, shellinabox) in the main README, possibly draw a detailed schematic.  

   2. Figure out how to setup the grafana dashboards as automatically as possible (importing JSON?, CLI?, copy DB and files?)
    

 # Screenshots:
![](https://github.com/BenGSt/raspberrypi_for_SpinMaster/blob/Ben/images/web_interface_ver1.png)
 
.

![](https://github.com/BenGSt/raspberrypi_for_SpinMaster/blob/Ben/images/web_interface_ver1_pic2.png)