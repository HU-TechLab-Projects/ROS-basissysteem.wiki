Het doel van deze pagina is studenten ondersteunen bij het installeren en gebruiken van ROS.
Omdat ROS een grootte library is zal er gefocust worden op de installatie, het basisgebruik van de ROS-omgeving en het publishen en subscriben van data.


## Installatie
Om de installatie van ROS te versimpelen worden twee methodes met dit doel beschikbaar gesteld, elk met een eigen voor- en nadeel. Beiden zijn beschikbaar voor Ubuntu op de computer en Ubuntu MATE op de Raspberry Pi.

De eerste methode is een installatiescript bedoelt voor Ubuntu systemen. Dit script is beschikbaar  op [github](https://github.com/HU-TechLab-Projects/ROS-basissysteem/tree/master/Installscript). Het voordeel aan het gebruik van dit script is dat het op al bestaande systemen kan worden toegevoegd. Dit is ook meteen het nadeel: het past dingen op het systeem aan. Dus als het niet gewenst is dat er op je os bepaalde aanpassingen gedaan worden is het beter om het script op een schone installatie of virtual machine uit te voeren.

De onderdelen die worden aangepast door dit script zijn:

- De apt-get PPA.
  - De PPA van ROS wordt toegevoegd zodat apt deze kan installeren.
- De Avahi daemon
  - Zie MDNS
- De gebruiker die het script uitvoert wordt toegevoegd aan de dialout groep.
  - Dit zodat ROS modulles die deze gebruiker aanroept gebruik kunnen maken van de seriele poort.
- ROS systeemvariabelen worden toegevoegd aan het bashrc file.
  - Dit zorgt er voor dat de variabelen worden ingeladen elke keer dat een terminal wordt geopend.

Als alternatief zijn er ook een images beschikbaar bij Brian van der Bijl of Wouter van Ooien. Deze images komen met een voor geconfigureerde ROS installatie en zijn beschikbaar voor Virtualbox en Raspberry Pi. Het nadeel van deze images is dat, om te voorkomen dat een al bestaande installatie wordt overschreven, dit in een virtuele omgeving(PC), of op een schone SD kaart(Pi) geïnstalleerd moet worden.

## Troubleshooting

### Invalid key
Tijdens het installeren of updaten van ROS kan het voorkomen dat er een "NO_PUBKEY" error wordt gegeven. De meestvoorkomende reden hiervoor is dat de key die het script gebruikt tijdens installatie out of date is. Het commando dat wordt gebruikt in het script om deze key toe te voegen is:

```shell
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```

In dit geval kan er op [de ROS installatie pagina voor ubuntu](http://wiki.ros.org/melodic/Installation/Ubuntu) gevonden worden wat het meest recente commando hier voor is. Dit commando kan vervolgens los worden uitgevoerd in de terminal of het commando in het script kan worden vervangen.



## MDNS

MDNS wordt gebruikt om er voor te zorgen dat computers met een ROS installatie elkaar met naam kunnen aanspreken in plaats van IP adressen zonder dat er hiervoor een centrale DNS nodig is.
Als je meer wil weten over Avahi en MDNS zie [deze link.](https://linux.die.net/man/8/avahi-daemon)

Belangrijk om te weten voor gebruikers is dat in de configuratie die gebruikt wordt de Avahi daemon gebruik maakt van de computernaam om zichzelf bekend te maken op het netwerk. Dit betekent dat gebruikers in het zelfde netwerk er voor zullen moeten zorgen dat alle computers een unieke naam hebben. Voor het aanpassen van de computernaam op ubuntu zie [deze link.](https://linuxize.com/post/how-to-change-hostname-on-ubuntu-18-04/)

## ROS Variabelen
Om nodes aan elkaar te verbinden gebruikt ros twee variabelen:
- ROS_MASTER_URI
  - verwijst naar machine waar de ROS-CORE draait
- ROS_IP
  - Adress van de huidige machine. Wordt door de ROS-CORE gebruikt om de huidge machine te identificeren.

Door het gebruik van MDNS is het mogelijk om de naam van de computer met de suffix ".local" te gebruiken voor de ROS_IP variabele. Het configureren van de ROS_MASTER_URI is iets complexer. In de home folder staat na gebruik van het installatiescript (of standaard in geval van het image) een bestand genaamd "variables.sh". Dit bestand bevat de volgende regels.

```shell
ROS_MASTER_HOSTNAME=ros-master
ROS_PORT=11311
```

De variabele ROS_MASTER_HOSTNAME en ROS_PORT worden gebruikt om, respectievelijk, de naam van de computer waar de ROS-CORE op draait en de poort waarop het toegankelijk is te identificeren. Als de naam of poort niet correct zijn kunnen deze aangepast worden door ze in dit bestand aan te passen.

```shell
ROS_MASTER_HOSTNAME=correct-master-name
ROS_PORT=5643
```

Deze variabelen worden elke keer dat er een terminal wordt gestart opnieuw ingeladen. Dit is niet globaal dus alle terminals die open staan als deze variabelen worden aangepast zullen moeten worden herstart om de variabelen in te laden.

## Gebruik van ROS
Voor het inhoudelijke gebruik van ROS bestaan er al een [aantal tutorials](http://wiki.ros.org/ROS/Tutorials/) die uitleg geven over hoe ROS gebruikt moet worden. Naast deze tutorials zijn er nog een aantal onderwerpen, die niet expliciet in deze tutorials worden genoemd, waar het fijn is om kennis van te hebben.

- [De naamconventie van nodes etc. binnen ROS](http://wiki.ros.org/Names)
- [Hoe variabelen werken in CMAKE](https://cmake.org/cmake/help/v3.0/command/set.html)
- Dat ROS workspaces gemaakt met catkin via git verspreid kunnen worden.
  - Als een nieuwe node via git wordt gedownload is het nodig het  "catkin_make install" comando uit te voeren voordat ROS de node ziet en hij met rosrun kan worden uitegevoerd.
- Op de Raspberry Pi is het verstandig om het "catkin_make" commando uit te voeren met de parameters "-j1 -l1" parameters om te voorkomen dat het compileren van code al het RAM-geheugen consumeert.
  - voorbeeld: "catkin_make -j1 -l1", “catkin_make install -j1 -li”
