# Reflections:
## Week 1 + 2
* My biggest issue this week was mounting the ESXi iso. I needed a flash drive put onto my server in order to download it.
* Another issue I had was figuring out the new syntax for vyos when configuring the system.
* Other than the couple issues I had, these two weeks went fairly well.

## Week 3
* My biggest issue with Milestone 3.1 was setting everything up using PowerShell instead of using the server manager. I wasn't used to doing it that way and finding the commands and typing them out correctly took some time, but I got it all done.
* With milestone 3.2, I got stuck on installing vCenter because my ESXi host wasn't connecting for some reason. (Fix: set service dns forwarding system)

## Week 4 + 5
* At the beginning of milestone 4, I had trouble logging into vcenter which pushed me back a little bit. Devin was able to help me get in and my issue was a silly typo (like usual). While installing fog I didn't change the firewall before doing the install so I wasn't able to ssh or access the fog website in order to install/upadate the service. I had to go back to do this before the install which took some time. Also, when creating my own FOG image of Centos7, I forgot to put it on the WAN network instead of the VMWare network so the Fog server wasn't picking up the image for a while. Overall, I thought this milestone was a fun one and I felt like I really got the hang of it by the end. It may have been very time consuming, but it was enjoyable.

## Week 6
* I had a decent amount of trouble creating the script because I'm not great at coding. It took a decent amount of time to make, however, I didn't come across many issues. One of the only issues was when I would secure the password by using asterisk instead of clear-text, it would say the password was wrong every time.

## Week 7 (Milestone 6)
* Wow, what a week. I had many issues with my scripts due to small typos in them, however, I understood pretty much everything. I'm feeling good about this week and what I accomplished.

## Week 8
* This week was very tough. I had a couple of major issues that took me a while to figure out. Starting with my 480-fw, I did not have a next-hop for the BLUE-LAN network so nothing was going through to the VM's on that network. Another issue I had was with my SSH keypair not working. Eventually I figured out that I never did the "ssh-add" command to get my public key and I was using another boxes public key. Lastly, trying to do the networking on ubuntu was pretty hard and it took a while to figure out how to do it correctly. It took me a few tries and a lot of frustration.

## Week 9
* This week started off rough. My first issue was that my ben-adm lost its password and I had many troubles trying to reset it. After that, I had an issue with my vyos static mapping yml file that turned out to just be a typo (this took me hours to figure out). Another issue I came across which effected almost everything I did in powershell was that I was signed into the esxi server with both ben-adm and administrator@vsphere in my powershell shell. This was causing everything to turn twice, once on ben-adm and once on administrator. 

## Week 10
* My main issue was with my test-users-with-Passwords.csv file. There was a space before every user, so it wasn't being read correctly when trying to add the users to groups. I had many other issues along the rest of the way, but I got through them all in the end.

## Week 11
* This week wasn't too bad especially since milestone 10 was fairly straightforward. I ran into a few minor issues, but overall it went well.

## Week 12
* A nice week with my family for Thanksgiving break!

## Week 13 (Milestone 11)
* I had trouble at the beginning of the lab because I wasn't able to mount the Ubuntu iso to my server. This was an issue out of my control (I think), so Devin had to help me with it. The rest of the milestone was pretty straight forward and I really didn't run into any issues.

## Week 14 (Milestone 12)
* I didn't really have many issues this week, however, on the last part of the milestone I tried to direct the nginx index.html file to usr/local but it was /usr/share instead. This only took a quick google to figure out.