Configure Parallels to use Shared Networking.

1. Open the Virtual Machine menu or Alt-click (Option-click) the Parallels icon in the Mac menu bar (in the Crystal view mode) and choose Configure.
1. In the Virtual Machine Configuration dialog, click Hardware and select this device name in the sidebar.
1. Choose "Network 1" and set "Shared Network" for "Type" from the dropdown.

![network-windows](https://cloud.githubusercontent.com/assets/218624/3943666/67cdc984-25bc-11e4-83c7-a589b06610da.png)

Turn on "Show Parallels Adapter in System Preferences".

1. Open Parallels preferences
1. Go to Networking tab.
1. Enable check box "Show in the System Preferences" for both HostOnly and Shared.

![advanced](https://cloud.githubusercontent.com/assets/218624/3943664/67ac293c-25bc-11e4-9629-c2228928b822.png)

Get Parallels IP from the Mac System Preferences:

![network-mac](https://cloud.githubusercontent.com/assets/218624/3943665/67cdaa76-25bc-11e4-845d-367e35672e8d.png)

Edit the HOSTS file on the Windows side:

![hosts](https://cloud.githubusercontent.com/assets/218624/3943663/67a51ab6-25bc-11e4-853a-1407c76d8516.gif)

Done!

### Useful:

* [Thread: Access Mac OS10.6 Virtual Hosts Using Parallels 5.0](http://forum.parallels.com/showthread.php?98075-Access-Mac-OS10-6-Virtual-Hosts-Using-Parallels-5-0&p=425529&viewfull=1#post425529)
* [Changing your hosts file in Vista](http://geekswithblogs.net/thibbard/archive/2006/12/13/changingyourhostsfileinvista.aspx)
