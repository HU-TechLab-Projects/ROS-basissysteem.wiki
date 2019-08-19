Het doel van deze pagina is studenten een basisbegrip te geven van NanoPb zodat deze in gebruik genomen kan worden. Voor geavanceerdere implementaties van messages kan er altijd gerefereerd worden naar de documentatie van NanoPb en Protobuf zelf.

- [NanoPb API documentatie](https://jpa.kapsi.fi/nanopb/docs/reference.html)
- [NanoPb concepts](https://jpa.kapsi.fi/nanopb/docs/concepts.html)
- [Protobuf "proto3" language guide](https://developers.google.com/protocol-buffers/docs/proto3)


# Installatie


Download de laatste stabiele versie van NanoPb [hier.](https://jpa.kapsi.fi/nanopb/download/)
Pak het archief uit op de gewenste locatie en NanoPB is klaar voor gebruik.

Er bestaat geen voorgecompileerde versie van NanoPB voor gebruik op de Raspeberry Pi.
Wel is het mogelijk om de gegenereede code te gebruiken als er projecten op de Raspeberry Pi gecompileerd worden.

# Gebruik

## NanoPb files en variabelen
De NanoPb library biedt een makefile aan waarin de benodigde variabelen worden gedefinieerd om de NanoPb generator vanuit een makefile correct aan te roepen.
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

De eerste regel die we gaan toevoegen is de regel voor het omzetten van een .proto file naar de C headers. De protofile die voor dit voorbeeld wordt gebruikt is "example.proto". Hoe deze file in elkaar zit wordt verderop besproken.

```make
proto: example.proto
  $(PROTOC) $(PROTOC_OPTS) --nanopb_out=. example.proto
```

Deze regel in de makefile zorgt er voor dat als het commando "make proto" gegeven word de NanoPb generator het bestand example.proto omzet naar example.pb.c en example.pb.h.
De variable $(PROTOC) verwijst naar de binary van de generator zodat deze wordt aangeroepen en $(PROTOC_OPTS) geeft de generator de opties om NanoPb te kunnen gebruiken.
De optie --nanpb_out=. geeft aan dat de output van de generator in de NanoPb C stijl source en header moet zijn.

In de makefile van HWLIB projecten bestaat ook de SEARCH variable. Zoals in de makefile zelf beschreven kan hiermee aangeven worden of er nog andere locaties zijn waar naar bestanden voor dit project gezocht moet worden.
```make
SOURCES := example.pb.c pb_common.c pb_decode.c pb_encode.c
SEARCH  := $(NANOPB_DIR)
```
Door $(NANOPB_DIR) op te geveven als een zoeklocatie en de NanoPb source bestanden, pb_common.c, pb_decode.c, pb_encode.c en example.pb.c, opgeven bij de variable SOURCES. Wordt het mogelijk voor de C++ compiler om binaries te compileren die gebuik maken van NanoPB.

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

Dit is de basis van hoe te compileren

# Message files

NanoPb genereerd source en header files op basis van een ".proto" file. In dit bestand wordt gedefineerd welke datavelden een bericht heeft. Het voorbeeld wat hier wordt gegeven is het minimale dat nodig is voor het gebruik van NanoPb. Voor het genereren van complexere berichten is [hier](https://developers.google.com/protocol-buffers/docs/proto3) de volledige documentatie van de proto3 syntax beschikbaar. Dit is ook de syntax die in dit voorbeeld wordt gebruikt en wordt aanbevolen over het gebruik van de proto2 syntax omdat de proto3 syntax actiever wordt onderhouden.

 Hier volgt een voorbeeld van een ".proto" file in de proto3 syntax met simpele waardes:
```cpp
# example.proto
syntax = "proto3";

message TrueMessage {
    bool  istrue  = 1;
    int32 msgnum  = 2;
}
```
In dit voorbeeld maaken we een bericht aan met de naam TrueMessage. Dit bericht heeft twee velden: istrue met het type bool,en msgnum met het type int32. Een overzicht van datatypes en waar ze mee overeenkomen in c++ is [hier](https://developers.google.com/protocol-buffers/docs/proto3#scalar) te vinden. De nummers die aan de velden worden toegewezen representeren niet de waardes die in de velden worden opgeslagen maar zijn unieke nummers die gebruikt kunnen worden bij het handmatig encoderen en decoderen van berichen. Dit is een onderwerp wat in deze tutorial niet verder aan de orde komt maar voor de geintresseerde is [hier](https://jpa.kapsi.fi/nanopb/docs/reference.html#defining-the-options-in-a-options-file) een link naar de API reffrence van NanoPb waar de geavanceerdere functies van NanoPb in worden beschreven.

Met een bericht zoals hierboven gedefineerd genereerd NanoPb de volgende dingen:

```cpp
# truemessage.proto
//het struct waar de waardes in worden opgeslagen
typedef struct _TrueMessage {
    bool istrue;
    int32_t msgnum;
} MyMessage;
// definities van de initializer values voor het struct
#define TrueMessage_init_zero     {false, 0}
/* Het is mogelijk om default values te generen voor een struct
maar deze tutorial gaat hier niet verder op in
indien niet gedefineerd zijn de default values identiek aan de zero values */
#define TrueMessage_init_default  {false, 0}

// Field tags die gebruikt kunnen worden voor handmatig endoderen en decoderen
#define TrueMessage_istrue_tag  1
#define TrueMessage_msgnum_tage 2

// Een array die de velden van het bericht representeert
extern const pb_field_t TrueMessage_fields[3];

// En een definite van de groote van het bericht
#define TrueMessage_size                12
```

Op het moment dat er een bericht gemaakt wordt met strings of herhaalde variabelen wordt het allemaal wat ingewikkelder. Voor deze dingen genereerd NanoPb callback types.

```cpp
# myproto.proto
syntax = "proto3";
message MyMessage {
    string name         = 1;
    repeated int32 ids  = 2;
}

// resulteerende struct
typedef struct _MyMessage {
    pb_callback_t name;
    pb_callback_t ids;
} MyMessage;
```

Deze callback types verwachten een callback functie die aan hun verteld wat er geencode wordt. Dit zorgt voor dat er dynamisch strings en arrays in een message verwerkt kunnen worden. Documentatie betreffende de callback functies is [hier](https://jpa.kapsi.fi/nanopb/docs/concepts.html#field-callbacks) te vinden. Ook is het zo dat de message size niet beschikbaar is op het moment dat er callback types worden gebruikt.

Als het gebruik van callabck functies voor het invullen van velden niet gewenst is dan kan er in een .options file, in de zelfde map als de .proto, een maximale lengte voor strings en een maximaal aantal herhalingen voor een repeated veld worden gedefineerd. Het defineren van deze waardes zorgt er voor dat de callback types worden vervangen door een array van statische lengte. Meer informatie over de configuratie van een .options file is [hier](https://jpa.kapsi.fi/nanopb/docs/reference.html#proto-file-options) te vinden.

```cpp
# myproto.options
MyMessage.name         max_size:40
MyMessage.ids          max_count:5

//resulteerende struct
typedef struct _MyMessage {
    char name[40];
    pb_size_t ids_count;
    int32_t ids[5];
} MyMessage;
```

Nu dat het bekend is hoe de NanoPb generator gebruikt moet worden volgt hier een voorbeeld van het gebruik van NanoPb voor de communicatie tusen een Arduino en een Ubuntu systeem.

 [insert link to Proof of Concept between arduino and pc here]
