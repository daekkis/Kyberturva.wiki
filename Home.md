# VMWare-verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen: 

![cyberturva Diagram drawio](https://github.com/daekkis/Kyberturva/assets/156065221/a376f44a-1fe6-41ba-ba1c-8c82519cdb25)

## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle. 