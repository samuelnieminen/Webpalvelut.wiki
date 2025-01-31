# Sähköinen asiointipalvelu
Yritys myy ja markkoinoi sähköisiä paikkatietopalveluita. Niitä tuotetaan eri tekniikoilla. Yhteistä niille on, että asiakas käyttää niitä selaimen avulla. Palveluihin päästään yrityksen web-sivustolta. Palveluita tuottavat palvelimet halutaan suojata suoralta käytöltä. Asiakkaat eivät koskaan pääse niihin internetistä käsin. Liikenne sallitaan ainoastaaan edustapalvelimena toimivalla **NGINX**-web-palvelimelle. 


## NGINX-palvelin
Palvelin luodaan **Hyper-V**-virtuaalikoneella, jonka käyttöjärjestelmänä on **Debian 12**.


Virtuaalikoneen asetusten yhteenveto;

```
Name: webdeb
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\webdeb\webdeb\Virtual Hard Disks\webdeb.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.9.0-amd64-netinst.iso
```

Koneelle määritelllään kiinteä IP-osoite `192.168.222.70/24`.


