
# Caddy-verkkopalvelimen automaattinen käyttöönotto Ansiblella

Tämä projekti asentaa ja konfiguroi toimivan Caddy-verkkopalvelimen Debian 13 (Trixie) -palvelimelle Ansiblea käyttäen.

<img width="1650" height="538" alt="image" src="https://github.com/user-attachments/assets/4a120394-c186-43ac-8cda-8e8a074f4ae7" />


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

<img width="245" height="178" alt="image" src="https://github.com/user-attachments/assets/a9dda697-abcb-4e2a-a3f8-404241224374" />


## Käyttöönotto

Projekti on testattu Debian 13 (Trixie) -järjestelmässä. Käyttäjällä tulee olla sudo-oikeudet ohjelmien asentamista varten.

Ansible ja Git:

`sudo apt update`  

`sudo apt install ansible git -y`

Kloonaa repository Debianille:

`git clone https://github.com/asikainenmaria/miniprojekti-Palvelinten-Hallinta.git`

Siirry kansioon:

`cd miniprojekti-Palvelinten-Hallinta`

Suorita playbook:

`ansible-playbook -i inventory site.yml --ask-become-pass`

Tarkista että Caddy-palvelu on käynnissä:

`systemctl status caddy`

Avaa verkkosivu selaimessa:

http://PALVELIMEN-IP

  
## Toiminnan testaus:

Selaimessa http://IP-OSOITE/ TAI curl localhost

## Idempotenttisuus

Playbook suoritettiin uudelleen onnistuneen asennuksen jälkeen. Toisella ajokerralla Ansible raportoi changed=0, mikä osoittaa ratkaisun olevan idempotentti eikä tarpeettomia muutoksia tehty järjestelmään.

## Yhteenveto

Projektissa toteutettiin Caddy-verkkopalvelimen automaattinen käyttöönotto Ansiblella Debian 13 -palvelimelle. Ratkaisu mahdollistaa palvelimen nopean käyttöönoton yhdellä komennolla ja osoittaa infrastruktuurin hallinnan koodina sekä idempotentin konfiguroinnin periaatteet käytännössä.

## Lisenssi 
- GNU General Public License v3.0

