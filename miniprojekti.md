
# Caddy-verkkopalvelimen automaattinen käyttöönotto Ansiblella

Tämä projekti asentaa ja konfiguroi toimivan Caddy-verkkopalvelimen Debian 13 (Trixie) -palvelimelle Ansiblea käyttäen.

<img width="861" height="406" alt="Näyttökuva 2026-11-30 kello 15 05 31" src="https://github.com/user-attachments/assets/f0766f1a-0e15-4191-8cfc-f3a1040355f3" />


## Tekijät

- Maria Asikainen
- Roni Helin

## Projektin tarkoitus

Projektin tavoitteena on automatisoida Caddy-verkkopalvelimen asennus ja konfigurointi Debian 13 -palvelimelle Ansiblea käyttäen.
Playbook asentaa Caddyn, luo verkkosivun hakemiston, kopioi verkkosivun tiedostot palvelimelle, ottaa käyttöön Caddyn asetukset sekä käynnistää palvelun.
  
Ratkaisu on idempotentti, joten playbook voidaan suorittaa useita kertoja ilman tarpeettomia muutoksia järjestelmään.

## Projektissa toteutetaan

- Caddy-verkkopalvelimen automaattinen asennus Ansiblella
- Caddyn asetustiedoston (Caddyfile) käyttöönotto
- Verkkosivun juurihakemiston luominen
- HTML-sivun kopiointi palvelimelle
- Verkkopalvelimen automaattinen käynnistäminen
- Palvelun automaattinen käynnistyminen järjestelmän käynnistyessä
- Palvelun toiminnan testaus selaimella ja curl-komennolla
- Idempotentin konfiguraation toteuttaminen Ansiblella
- Rikkoutuneen palvelun automaattinen palauttaminen playbookin avulla
- Infrastruktuurin hallinta koodina (Infrastructure as Code)

## Käytetyt teknologiat:

- Debian 13 (Trixie)
- Ansible
- Caddy
- SSH
- Git
- GitHub

## Projektin rakenne

<img width="183" height="123" alt="Näyttökuva 2026-11-30 kello 14 28 44" src="https://github.com/user-attachments/assets/d9a475d4-0956-4878-b442-103c847c478f" />


## Käyttöönotto

Suoritetaan playbook:

- ansible-playbook -i inventory site.yml --ask-become-pass

## Tarkistetaan palvelun tila:

- systemctl status caddy
  
## Toiminnan testaus:

Selaimessa http://81.27.98.53/ TAI curl localhost

## Idempotenttisuus

- Suoritetaan playbook jotta saadaan changed=0

- Tämä osoittaa, että ratkaisu on idempotentti eikä tee tarpeettomia muutoksia.

## Yhteenveto

Projektissa toteutettiin Caddy-verkkopalvelimen automaattinen käyttöönotto Ansiblella Debian 13 -palvelimelle. Ratkaisu mahdollistaa palvelimen nopean käyttöönoton yhdellä komennolla ja osoittaa infrastruktuurin hallinnan koodina sekä idempotentin konfiguroinnin periaatteet käytännössä.

## Lisenssi 
- GNU General Public License v3.0

