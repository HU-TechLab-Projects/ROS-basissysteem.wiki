# Installatie
De installatie van NanoPb is een simpel proces

Download de laatste stabiele versie van NanoPb [hier.](https://jpa.kapsi.fi/nanopb/download/)
Pak het archief uit op de gewenste locatie en NanoPb is klaar voor gebruik.

# Gebruik
## NanoPb files en variabelen
De NanoPb library bied een makefile aan waarin de benodigde variabelen worden gedefinieerd om de NanoPb generator vanuit een makefile correct aan te roepen.
Om gebruik te maken van deze variabelen moet de makefile van NanoPb toegevoegd worden aan de makefile die voor de compilatie van de code zorgt.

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
## HWLIB makefile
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
CPPFLAGS = -Wall -Werror -g -O0

#source files in this project (main.* is automatically assumed)
SOURCES := 

# header files in this project
HEADERS :=

# other places to look for files for this project
SEARCH  :=

# set RELATIVE to the next higher directory
# and defer to the appropriate Makefile.* there
RELATIVE := ..
include $(RELATIVE)/makefile.link

```
### Compileren voor de Arduino
De regel die nanopb.mk include zodat de NanoPb variabelen beschikbaar worden is al toegevoegd in dit voorbeeld. Net zoals in het eerste voorbeeld staat de "nanopb" folder in onze projectmap.

De eerste regel die we gaan toevoegen is de regel voor het omzetten van een .proto file naar de c headers. De protofile die voor dit voorbeeld wordt gebruikt is example.proto. Hoe deze file in elkaar zit wordt verderop besproken.

```make
proto: example.proto
  $(PROTOC) $(PROTOC_OPTS) --nanopb_out=. example.proto
```

Deze regel in de makefile zorgt er voor dat als het commando "make proto" gegeven word de NanoPb generator het bestand example.proto omzet naar example.pb.c en example.pb.h.
De variable $(PROTOC) verwijst naar de binary van de generator zodat deze wordt aangeroepen en $(PROTOC_OPTS) geeft de generator de opties om NanoPb te kunnen gebruiken.
De optie --nanpb_out=. geeft aan dat de output van de generator de NanoPb C stijl source en header moet genereren.

In de makefile van HWLIB projecten bestaat ook de SEARCH variable. Zoals in de makefile zelf beschreven kan hiermee aangeven worden of er nog andere locaties zijn waar naar bestanden voor dit project gezocht moet worden. 
```make
SOURCES := example.pb.c pb_common.c pb_decode.c pb_encode.c
SEARCH  := $(NANOPB_DIR)
```
Door $(NANOPB_DIR) op te geveven als een zoeklocatie en de NanoPb source bestanden, pb_common.c, pb_decode.c, pb_encode.c en example.pb.c, opgeven bij de variable SOURCES kan de compiler alle benodigde bestanden vinden om het project te compileren met de "make" of "make run" commando's.

### Native compilatie
Omdat het mogelijk is om met NanoPb  communicatie tussen de Arduino en een hoger platform (bijvoorbeeld een PC of Raspeberry Pi) te implementeren is het ook handig om te weten hoe NanoPb gebruikt kan worden voor het compileren van native programma's. Hiervoor worden de volgende regels toegevoegd.

```make
CPPFLAGS += -I$(NANOPB_DIR)

native: native.cpp $(NANOPB_CORE)
  g++ native.cpp simple.pb.c $(NANOPB_CORE) $(CPPFLAGS) -o native
```
De eerste regel, CPPFLAGS, heeft een gelijke functionaliteit als de SEARCH variable, hij geeft aan dat de compiler in $(NANOPB_DIR) moet zoeken naar bestanden die nodig zijn voor compilatie.  De tweede regel geeft de mogelijkheid om met het commando "make native" een binary te compileren die gebruik maakt van de NanoPb functionaliteiten. het g++ commando roep de C++ compiler aan met de source files. Native.cpp bevat in dit geval de main functie van het programma. De $(NANOPB_CORE) variabele geeft aan de compiler de benodigde bestanden voor het gebruik van NanoPb. 

Na het toevoegen van al deze regels aan de makefile kan de makefile zowel native als voor de Arduino binaries compileren die gebruik maken van NanoPb. Deze uiteindelijke makefile ziet er zo uit:

### Uiteindelijke makefile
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
CPPFLAGS = -Wall -Werror -g -O0
CPPFLAGS += -I$(NANOPB_DIR)

proto: example.proto
  $(PROTOC) $(PROTOC_OPTS) --nanopb_out=. example.proto

native: native.cpp $(NANOPB_CORE)
  g++ native.cpp simple.pb.c $(NANOPB_CORE) $(CPPFLAGS) -o native

#source files in this project (main.* is automatically assumed)
SOURCES := example.pb.c pb_common.c pb_decode.c pb_encode.c

# header files in this project
HEADERS :=

# other places to look for files for this project
SEARCH  := $(NANOPB_DIR)

# set RELATIVE to the next higher directory
# and defer to the appropriate Makefile.* there
RELATIVE := ..
include $(RELATIVE)/makefile.link

```




