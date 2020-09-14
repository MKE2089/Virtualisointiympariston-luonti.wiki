## Kone HV01


| Ominaisuus | Tiedot |
| ---------- | ------ |
| Koneen nimi | HV01 (virtuaali) |
| Pääkäyttäjä | Administrator |
| Pääkäyttäjän salasana | Q2werty |
| Käyttöjärjestelmä | Windows Server 2019 EN Standard (Desktop Experience) |
| IP-osoite | 192.168.196.10 |
| Aliverkonpeite | 255.255.255.0 |
| Gateway | 192.168.196.2 (VMware) | 
| DNS | 127.0.0.1 |

HUOM: Virtuaalikone on asetettu käyttämään BIOS:ia UEFIN sijaan.

## HV01 - Palvelut

### Active Directory, AD

Asennettiin ``` Active Directory Domain Services ``` käyttäen Dashboard:in Add Roles and Features toimintoa. Luotiin uusi "metsä" (forest) nimellä 

```
firma.intra
```
| AD:n ominaisuudet | Tiedot |
| ----------------- | ------ |
| Domain | firma.intra |
| NETBIOS-nimi | FIRMA |
| AD:n palautuksen salasana | Q2werty |
| AD toiminintataso (functional level) | 2016 |

## Kone HV02B

## HV02B - Palvelut

### Active Directory, AD

| Ominaisuus | Tiedot |
| ---------- | ------ |
| Koneen nimi | HV02 (virtuaali) |
| Pääkäyttäjä | Administrator |
| Pääkäyttäjän salasana | Q2werty |
| Käyttöjärjestelmä | Windows Server 2019 EN Standard (CORE) |
| IP-osoite | 192.168.196.20 |
| Aliverkonpeite | 255.255.255.0 |
| Gateway | 192.168.196.2 (VMware) | 
| DNS | 127.0.0.1 |

Käskyllä ``` sconfig.cmd ``` suoritettiin asennus.

Liitettiin HV02 olemassaolevaan domainiin ``` firma.intra ```

HUOM: Virtuaalikone on asetettu käyttämään BIOS:ia UEFIN sijaan.








