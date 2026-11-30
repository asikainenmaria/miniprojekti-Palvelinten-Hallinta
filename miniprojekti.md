
# Caddy-verkkopalvelimen automaattinen käyttöönotto Ansiblella

Tämä projekti asentaa ja konfiguroi toimivan Caddy-verkkopalvelimen Debian 13 (Trixie) -palvelimelle Ansiblea käyttäen.

![Kuvakaappaus projektista](images/screenshot.png)

## Tekijät

- Maria Asikainen
- Roni Helin

## Projektin tarkoitus

Projektin tavoitteena on automatisoida Caddy-verkkopalvelimen asennus ja konfigurointi Debian 13 -palvelimelle Ansiblea käyttäen.

Projekti suoritetaan ajamalla Ansible-playbook, joka asentaa Caddyn, luo verkkosivun hakemiston, kopioi verkkosivun tiedostot palvelimelle, asettaa Caddyn konfiguraation sekä käynnistää palvelun. Lisäksi playbook varmistaa, että palvelu käynnistyy automaattisesti myös palvelimen uudelleenkäynnistyksen jälkeen.

Ratkaisu on idempotentti, joten playbook voidaan suorittaa useita kertoja ilman tarpeettomia muutoksia järjestelmään.

## Käytetyt teknologiat:

- Debian 13 (Trixie)
- Ansible
- Caddy
- SSH
- Git
- GitHub

## Projektin rakenne

<img width="183" height="123" alt="Näyttökuva 2026-11-30 kello 14 28 44" src="https://github.com/user-attachments/assets/d9a475d4-0956-4878-b442-103c847c478f" />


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

## Ajo

Suoritetaan playbook:

- ansible-playbook -i inventory site.yml --ask-become-pass

## Tarkistetaan palvelun tila:

- systemctl status caddy

## Testataan ssh yhteydellä:   

- ssh USER@81.27.98.53
  
## Testataan verkkosivu:

http://81.27.98.53/

## Idempotentti

- Suoritetaan playbook jotta saadaan changed=0

- Tämä osoittaa, että ratkaisu on idempotentti eikä tee tarpeettomia muutoksia.

## lisenssi 
- GNU General Public License v3.0

