# Tietoturva asetusten automatisointi Ansiblella

Tässä raportissa käydään läpi Jemiman ja Sofian Palvelinten hallinta -kurssin miniprojektin toteutusta ja tuotosta.

Projektin aiheena on automatisoida Ansiblella muutamia tärkeitä tietoturva asetuksia Debian 13-virtuaalikoneelle. Teimme tämän yhdessä gitin välityksellä.

## Virtuaalikoneiden asennus

Ensin asensimme itsellemme uudet Debian 13-virtuaalikoneet, jotta saimme työalustaksi tyhjät pohjat. Tähän käytimme ohjeena Punnalan raporttia 
(https://github.com/punnalathomas/linux-course/blob/main/h1-installing-linux.md).

Asennuksen yhteydessä loimme sudo käyttäjät. Asensimme koneille tarvittavat työkalut: gitin, ansiblen, micron ja treen. Teimme ssh-avaimet, jotka linkitimme GitHubeihimme
ja kloonasimme repositorion koneisiimme. 

Kloonauksen yhteydessä koneillemme tuli automaattisesti palvelinten-hallinta-projekti -niminen kansio, jonka sisään loimme ansible -kansion, jonka 
sisään aloimme työstämään projektia.

[kuva treestä]

Teimme tarvittavat alkuasetukset:

-Ansible.cfg -tiedostoon määritimme inventoryn (hosts.ini) ja `display_args_to_stdout = true`, jotta ajo tulostaa tehtävien argumentit.

-Hosts.ini -tiedostoon määritimme hallittaviksi koneiksi localhost sekä määritimme `ansible_python_interpreter=/usr/bin/python3` asetuksella python-tulkin.

-Site.yml -tiedostoon määritimme `hosts:all`, `become:true`, jotta Ansible voi käyttää sudoa sekä rooleihin lisäsimme roolit.

### Snapshot

Tässä vaiheessa otimme snapshotin koneen nykyisestä tilasta, kun tietoturva-asetuksia ei oltu vielä tehty. Tämä siksi, koska teimme projektin tekovaiheessa testiajoja, jolloin asetukset tulivat voimaan. Lopuksi voimme palata tilaan, jossa kone on vielä puhdas, ja voimme playbookilla todeta, että se toimii ja tuloksiksi tuli changed eikä ajo ole vain idempotentti.

### Ansibile toimimaan ilman ssh:ta 

Yksi automatisaation tehtävistämme oli asentaa ssh, joten meidän oli saatava Ansible toimimaan ilman ssh:ta. Lisäsimme hosts.ini -tiedostoon seuraavanlaisen rivin.

<img width="291" height="46" alt="kuva" src="https://github.com/user-attachments/assets/27379470-75a1-4903-9daf-c694f9198699" />

### Palomuurin asennus automaattisesti
Tämän koodin suorittamiseen on käytetty Ansible Community Documentation: community.general.ufw module – Manage firewall with UFW (n.d).
`ansible/roles/palomuuri/tasks/main.yml` polkuun asetetaan seuraavat asetukset:

```yaml
- name: Lataa UFW
  ansible.builtin.apt:
  name: ufw
  state: present
  update_cache: true

- name: Saapuva liikenne esto
  community.general.ufw:
     direction: incoming
     policy: deny

- name: Lähtevä liikenne sallinta
  community.general.ufw:
     direction: outgoing
     policy: allow

- name: SSH-yhteyden sallinta
  community.general.ufw:
     rule: allow
     port: "22"
     proto: tcp

- name: UFW käyttöönotto
  community.general.ufw:
     state: enabled
```

* `Lataa UFW` kohta varmistaa, että UFW on asennettuna ja päivittää APT-pakettien tiedot ennen asennusta.
* `Saapuva liikenne esto` estää ulkopuolelta tulevan liikenteen.
* `Lähtevä liikenne sallinta` sallii koneen muodostaa yhteyksiä ulospäin.
* `SSH-yhteyden sallinta`, SSH käyttää TCP-protokollaa portissa 22 oletuksena, jonka takia sen käyttö sallitaan tässä. SSH:n käyttämän portin liikenne piti sallia palomuurissa, jotta palvelinta voitaisiin hallita etänä SSH yhteyden avulla.
* `UFW käyttöönotto` aktivoi määritellyt säännöt.


## Lähteet
* Ovcharenko, A., Keskikangas, J & Kitsik, A. (n.d). community.general.ufw module – Manage firewall with UFW. Ansible Community Documentation. Luettavissa: https://docs.ansible.com/projects/ansible/devel/collections/community/general/ufw_module.html. Luettu: 29.11.2026.
