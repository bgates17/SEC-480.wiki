# Setting up AD:

## Starting up the ISO
* Go to datastore2 and download the Win server ISO file
* Create a new VM called server-2019-gui5, Windows 2016 or later
* Add another hard disk and make sure both are thin provisioned
* Change network to VM network and connect cd drive to the ISO

## Configuring server-2019-gui
* Go to cmd and type "sconfig"
* Set updates to manual, change the timezone to EST, and do all updates