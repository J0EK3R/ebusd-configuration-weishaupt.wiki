If you want to use the Weishaupt configuarion Software for Windows **WCDDiagnose** you have to use the original eBus-To-Serial Adaptor from Weishaupt called **W-EA**.

Normally you have to connect the W-EA adaptor directly to you Windows PC to watch the ebus-messages or get and set some parameters.

I have managed to connect the W-EA with a Serial-to-USB adaptor to a Raspberry 3 and offer access to the com-port by running the **ser2net** server.
On the client side - the Windows PC running WCMDiagnose - you need a **virtual serial port (VSP)** connected to the **ser2net** server.
I tried all the virtual serial port drivers out there in the internet but I managed to get a stable connection only with one: [HW Virtual Serial Port](https://www.hw-group.com//products/hw_vsp/index_en.html) - the single Port one, not the multi.

On the raspi you have to install **ser2net** und edit /etc/ser2net.conf like this

Acces to /dev/ttyUSB0 on TCP-Port 2001

`
2001:telnet:600:/dev/ttyUSB0:9600 8DATABITS EVEN 2STOPBIT
`

My Settings for the HW Virtual Serial Port are like this
* Log Enabled
* Purge Buffers when Port is Opened
* NVT Enabled
  * Remote Port Setup

_I run the **HW VSP** as standalone application, not as client-server application._
