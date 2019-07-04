# Installatie
De installatie van NanoPb is een simpel proces

Download de laatste stabiele versie van NanoPb [hier.](https://jpa.kapsi.fi/nanopb/download/)
Pak het archief uit op de gewenste locatie en NanoPb is klaar voor gebruik.

# Gebruik
NanoPb bied een makefile aan waarin de benodigde variabelen worden gedefinieerd om NanoPb vanuit een makefile aan te roepen.
Om gebruik te maken van deze variabelen moet de makefile van NanoPb toegeveogd worden aan de makefile die voor de compilatie van de code zorgt.

Dit kan gedaan worden relatief aan de makefile van een project.
```make
#In deze voorbeelden zit de nanopb folder in de project folder 
include nanopb/extra/nanopb.mk
```
Of met een absoluut pad vanaf de root
```make
include /home/(username)/myproject/nanopb/extra/nanopb.mk
```
De variabelen die in deze file worden gedefinieerd zijn als volgt:
```make
#Verwijzing naar de protoc generator binary
$(PROTOC)      
#Configuratie van de generator zodat hij NanoPb kan gebruiken
$(PROTOC_OPTS)
#Pad naar de NanoPb root folder 
$(NANOPB_DIR)
#Centrale bestanden voor het gebruik van NanoPb pb_encode.c, pb_decode.c en pb_common.c
$(NANOPB_CORE) 
```



```make
proto: simple.proto
	$(PROTOC) $(PROTOC_OPTS) --nanopb_out=. simple.proto

```

