Tips of settings and troubleshooting when there's communication problems between devices and Homekit bridges (e.g. Scrypted).
screenshots from ui controller version 6.4.54.0

First let's configure LAN network, go to "Settings"->"Networks" and select "Edit" on LAN

Enable [IGMP snooping](https://en.m.wikipedia.org/wiki/IGMP_snooping) so we don't flood our networks with to much multicast traffic, don't forget to save.
![enable igmp snooping](https://scrypted.jorgen.net/img/ui1_igmp.png)

Then go to "Settings"->"Wireless Networks" press "Edit" the wireless network you would like to add Homekit bridges from, make sure that "Block 
LAN to WLAN Multicast and Broadcast Data" is not checked!
![unblock lan to wlan multicast](https://scrypted.jorgen.net/img/ui2_blockmulticast.png)

Then make sure that "Enable multicast enhancement (IGMPv3)" is checked, and then save again.
![enable igmp v3](https://scrypted.jorgen.net/img/ui3_igmpv3.png)

Last but not least, go to "Settings"->"Services" and choose the "MDNS" tab and activate "Enable Multicast DNS" and "Apply Changes"

![enable multicast dns](https://scrypted.jorgen.net/img/ui3b_multicastdns.png)

But wait, if you don't want to enable MDNS and get everything reflected everywhere you can do a more granular setup, I borrowed a few links from ui-forum:
* [Basic IoT VLAN Setup](https://www.reddit.com/r/Ubiquiti/comments/gpyude/basic_iot_vlan_setup_discussion/)
* [My current IoT VLAN Firewall Rules](https://www.reddit.com/r/Ubiquiti/comments/glp6kp/compare_your_iot_vlan_firewall_rules_to_mine/)
* [Apple TV / AirPlay-Specific Settings](https://www.reddit.com/r/Ubiquiti/comments/gu2yox/iot_vlan_settings_specific_to_airplay_apple_tv/)

***

And now, if I still can't add my Scrypted bridge?

Start troubleshooting either by console or gui
1. Console, if you are running macos or windows with itunes installed you can use dns-sd tool and run: 
dns-sd -Z _hap._tcp local. first on a wired computer and then on a wireless computer, if the result differ then there is still a problem getting mdns traffic between the networks :(
![enable dns-sd screenshot](https://scrypted.jorgen.net/img/ui4_dnssd.png)

2. Gui, best tool I found is [Discovery](https://apps.apple.com/app/discovery-dns-sd-browser/id1381004916?mt=12) available both on macOS and iOS
![enable Discovery screenshot](https://scrypted.jorgen.net/img/ui5_discovery.png)