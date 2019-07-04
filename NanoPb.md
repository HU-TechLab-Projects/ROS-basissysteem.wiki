# Installatie
De installatie van NanoPb is een simpel proces

Download de laatste stabiele versie van NanoPb [hier.](https://jpa.kapsi.fi/nanopb/download/)
Pak het archief uit op de gewenste locatie en NanoPb is klaar voor gebruik.

# Gebruik
```make
proto: simple.proto
	$(PROTOC) $(PROTOC_OPTS) --nanopb_out=. simple.proto

```

