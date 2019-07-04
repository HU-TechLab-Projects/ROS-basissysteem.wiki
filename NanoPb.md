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
#Centrale bestanden voor het gebruik van NanoPb 
#pb_encode.c, pb_decode.c en pb_common.c
$(NANOPB_CORE) 
```
Deze variabelen kunnen gebruikt worden om in een makefile NanoPb een bericht te laten genereren en er voor te zorgen dat de juiste files worden meegecompileerd.
Voor dit voorbeeld breiden we een makefile van HWLIB uit.
```make
#============================================================================
#
# simple project makefile (just a main file)
#
# (c) Wouter van Ooijen (wouter@voti.nl) 2017
#
# Distributed under the Boost Software License, Version 1.0.
# (See accompanying file LICENSE_1_0.txt or copy at
# http://www.boost.org/LICENSE_1_0.txt)
#
#============================================================================
include nanopb/extra/nanopb.mk
#GOOGLE_DIR ?= $(HOME)/protobuf-3.7.1/src/
CPPFLAGS = -Wall -Werror -g -O0
CPPFLAGS += -I$(NANOPB_DIR)
#CPPFLAGS += -I$(GOOGLE_DIR)

proto: simple.proto
	$(PROTOC) $(PROTOC_OPTS) --nanopb_out=. simple.proto

#source files in this project (main.* is automatically assumed)
SOURCES := simple.pb.c pb_common.c pb_decode.c pb_encode.c

# header files in this project
HEADERS :=

# other places to look for files for this project
SEARCH  := $(NANOPB_DIR)

# set RELATIVE to the next higher directory
# and defer to the appropriate Makefile.* there
RELATIVE := ..
include $(RELATIVE)/makefile.link

```


