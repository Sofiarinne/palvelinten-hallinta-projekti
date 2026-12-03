# Tietoturva asetusten automatisointi Ansiblella

Tässä raportissa käydään läpi Jemiman ja Sofian Palvelinten hallinta -kurssin miniprojektin toteutusta ja tuotosta.

Projektin aiheena on automatisoida Ansiblella muutamia tärkeitä tietoturva asetuksia Debian 13-virtuaalikoneelle. Automatisoimme palomuuriasetukset, SSH-kovennuksen sekä tietoturvapäivitykset.

## Virtuaalikoneiden asennus

Ensin asensimme itsellemme uudet Debian 13-virtuaalikoneet, jotta saimme työalustaksi tyhjät pohjat. Tähän käytimme ohjeena Punnalan raporttia 
(https://github.com/punnalathomas/linux-course/blob/main/h1-installing-linux.md).

Asennuksen yhteydessä loimme sudo käyttäjät. Asensimme koneille tarvittavat työkalut: gitin, ansiblen, micron ja treen. Teimme ssh-avaimet, jotka linkitimme GitHubeihimme ja kloonasimme repositorion koneisiimme. 

Kloonauksen yhteydessä koneillemme tuli automaattisesti palvelinten-hallinta-projekti -niminen kansio, jonka sisään loimme ansible -kansion, jonka 
sisään aloimme työstämään projektia.

### Puurakenne:

<img width="253" height="242" alt="kuva" src="https://github.com/user-attachments/assets/efe22037-59a4-4dd4-aad8-39a41e57e4b2" />


Teimme tarvittavat alkuasetukset:

-Ansible.cfg -tiedostoon määritimme inventoryn (hosts.ini) ja `display_args_to_stdout = true`, jotta playbookin ajo tulostaa tehtävien argumentit.

-Hosts.ini -tiedostoon määritimme hallittaviksi koneiksi localhost sekä määritimme `ansible_python_interpreter=/usr/bin/python3` asetuksella python-tulkin.

-Site.yml -tiedostoon määritimme `hosts:all`, `become:true`, jotta Ansible voi käyttää sudoa sekä lisäsimme roolit

### Snapshot

Tässä vaiheessa otimme snapshotin koneen nykyisestä tilasta, kun tietoturva-asetuksia ei oltu vielä tehty. Tämä siksi, koska teimme projektin tekovaiheessa testiajoja, jolloin asetukset tulivat voimaan. Lopuksi voimme palata tilaan, jossa koneen asetukset ovat tyhjät, jotta voimme ajaa playbookin saaden tulokseksi changed ja nähdä konkreettisesti muutokset.

### Ansibile toimimaan ilman ssh:ta 

Yksi tehtävistämme oli automatisoida ssh:n asennus, joten meidän oli saatava Ansible toimimaan ilman ssh:ta. Lisäsimme hosts.ini -tiedostoon seuraavanlaisen rivin.

<img width="291" height="46" alt="kuva" src="https://github.com/user-attachments/assets/27379470-75a1-4903-9daf-c694f9198699" />

## Palomuurin asennus automaattisesti
Tämän koodin suorittamiseen on käytetty Ansible Community Documentation: community.general.ufw module – Manage firewall with UFW (n.d).
Ansible kansiossa polkuun `roles/palomuuri/tasks/main.yml` asetetaan seuraavat asetukset:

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
* `community.general.ufw` on Ansiblen moduuli, josta haetaan UFW-palomuuriin haluttuja asetuksia.
* `Lataa UFW` kohta varmistaa, että UFW on asennettuna ja päivittää APT-pakettien tiedot ennen asennusta.
* `Saapuva liikenne esto` estää ulkopuolelta tulevan liikenteen.
* `Lähtevä liikenne sallinta` sallii koneen muodostaa yhteyksiä ulospäin.
* `SSH-yhteyden sallinta`, SSH käyttää TCP-protokollaa portissa 22 oletuksena, jonka takia sen käyttö sallitaan tässä. SSH:n käyttämän portin liikenne piti sallia palomuurissa, jotta palvelinta voitaisiin hallita etänä SSH yhteyden avulla.
* `UFW käyttöönotto` aktivoi määritellyt säännöt.

## SSH kovennus

<img width="320" height="185" alt="kuva" src="https://github.com/user-attachments/assets/80de8e69-e134-4980-8175-c0493c81442d" />

-`lineinfile` -moduuli muokkaa tiedostosta tiettyä riviä

-`path` kertoo mitä tiedostoa muokataan

-`regexp` on hakutyökalu, jolla määritetään mikä rivi tiedostosta korvataan

-`"^#?PermitRootLogin"` ^ = rivin alku, #? = rivillä voi olla #-merkki tai sitten ei, PermitRootLogin = rivin pitää jatkua näillä kirjaimilla

-`line` määrittää sisällön, mitä riville korvataan vanhan sisällön tilalle

-`notify` ajaa handlerin, mikä käynnistää SSH-demonin uudelleen

<img width="518" height="318" alt="kuva" src="https://github.com/user-attachments/assets/9c1f4b7b-a8a6-43a3-886a-24826493c8e1" />

-Vaikka salasanakirjautumisen esto ja kirjautumisyritysten rajoittaminen menevät vähän ns. päällekkäin eikä kirjautumisyritysten rajoitus tuo paljoa lisäarvoa, tietoturvassa on silti hyvä, että suojaudutaan kerroksellisesti ja monella tasolla.

-Graafiseen käyttöliittymään yhdistämisen esto pienentää hyökkäyspinta-alaa.

## Automatisoidaan tietoturvapäivitykset
Tämän koodin tekemiseen on käytetty apuna Hillerin 2026 Automatic Security Updates with Ansible artikkelia. Tässä koodissa ladataan unattended-upgrades, määritetään tietoturvapäivitysten asetukset ja otetaan automaattiset päivitykset käyttöön päivittäin. Koodi tehdään ansible kansiossa polkuun `roles/päivitykset/tasks/main.yml`.

```yaml
- name: Lataa unattended-upgrades
  ansible.builtin.apt:
    name: unattended-upgrades
    state: present

- name: Määritä tietoturvapäivitykset
  ansible.builtin.copy:
    dest: /etc/apt/apt.conf.d/50unattended-upgrades
    content: |
      Unattended-Upgrade::Allowed-Origins {
        "${distro_id}:${distro_codename}-security";
      };
      Unattended-Upgrade::Automatic-Reboot "false";
    
- name: Automaattisten päivitysten käyttöönotto päivittäin
  ansible.builtin.copy:
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    content: |
      APT::Periodic::Update-Package-Lists "1";
      APT::Periodic::Unattended-Upgrade "1";
```
* `Lataa unattended-upgrades` kohta lataa unattended-upgrades ohjelman ja varmistaa, että se on asennettu. Unattended-upgrades on ohjelma, joka lataa tietoturvapäivityksiä automaattisesti.
  
* `Määritä tietoturvapäivitykset` kohdassa:
  * `ansible.builtin.copy` luo tai muokkaa tiedostoa. Tässä kohdassa muokataan 50unattended-upgrades sisältöä.
  * `dest: /etc/apt/apt.conf.d/50unattended-upgrades` dest kertoo mihin tiedosto tallennetaan. 50unattended-upgrades sisällä määritellään, millaisia päivityksiä unattended-upgrades asentaa automaattisesti. 50unattended-upgrades tulee unattended-upgrades ohjelman asennuksen mukana.
  * `content: |` määrittää tiedoston sisällön.
  * `Unattended-Upgrade::Allowed-Origins` määrittää mistä pakettivarastosta unattended-upgrades saa hakea ja asentaa päivityksiä.
    * `"${distro_id}:${distro_codename}-security";};` kohdassa `${distro_id}:` kohtaan määrittyy käyttöjärjestelmän nimi, `${distro_codename}` kohtaan määrittyy järjestelmän koodinimi ja `-security` määrittää, että asennetaan tietoturvaan liittyviä päivityksiä.
  * `Unattended-Upgrade::Automatic-Reboot "false";` estää automaattisen uudelleenkäynnistyksen päivitysten jälkeen.
    
* `Automaattisten päivitysten käyttöönotto päivittäin` kohdassa:
  * `ansible.builtin.copy` luo tai muokkaa tiedostoa. Tässä luodaan 20auto-upgrades tiedosto.
  * `dest: /etc/apt/apt.conf.d/20auto-upgrades` dest kertoo mihin tiedosto tallennetaan. Luodaan 20auto-upgrades. Se käyttää APT:n automaattisten päivitysten asetustiedostoja.
  * `APT::Periodic::Update-Package-Lists "1";` kohdassa `APT::Periodic` liittyy APT:n ajastettuihin toimintoihin ja tässä se päivittää pakettiluettelot kerran päivässä.
  * `APT::Periodic::Unattended-Upgrade "1";` suorittaa automaattisesti päivitykset kerran päivässä, jotka ylempi koodi kertoi.
 
## Playbookin ajo

<img width="626" height="217" alt="kuva" src="https://github.com/user-attachments/assets/b4fdd426-8258-4f3d-9b80-2897265907fd" />

### Ensimmäisen ajon jälkeen se on idempotentti.

<img width="620" height="136" alt="kuva" src="https://github.com/user-attachments/assets/8139af04-2268-4c85-91f8-1bba66c9133b" />


## Linkki kloonaamista varten

[git@github.com:Sofiarinne/palvelinten-hallinta-projekti.git](https://github.com/Sofiarinne/palvelinten-hallinta-projekti.git)

## Lähteet
* Hiller, D. 1.2.2026. Automatic Security Updates with Ansible. Hillerdaniel. Luettavissa: https://hillerdaniel.de/en/blog/ansible-security-updates. Luettu: 30.11.2026.

* Ovcharenko, A., Keskikangas, J & Kitsik, A. (n.d). community.general.ufw module – Manage firewall with UFW. Ansible Community Documentation. Luettavissa: https://docs.ansible.com/projects/ansible/devel/collections/community/general/ufw_module.html. Luettu: 29.11.2026.

* Ubuntu Server Documentation. (n.d). Automatic updates. Ubuntu Server. Luettavissa: https://ubuntu.com/server/docs/how-to/software/automatic-updates. Luettu: 30.11.2026.

* Ansible Community Documentation. (n.d). ansible.builtin.copy module - Copy files to remote locations. Ansible. Luettavissa: https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html. Luettu: 30.11.2026.

* Zakrissoni, D., Kitsik, A. & Munoz, J. Last Updated 30.11.2026.  ansible.builtin.lineinfile module – Manage lines in text files. Ansible Community Documentation. Luettavissa: https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/lineinfile_module.html. Luettu: 29.11.2026.

* Dhandala, N. 21.2.2026. How to Use Ansible local Connection Plugin. OneUpTime. Luettavissa: https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-local-connection-plugin/view. Luettu 29.11.2026.

* OpenBSD Project. 30.10.2026. sshd_config — OpenSSH daemon configuration file. Luettavissa: https://man.openbsd.org/sshd_config. Luettu 29.11.2026.

* Debian ManPages. 15.2.2025. sshd_config — OpenSSH daemon configuration file. Luettavissa: https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html. Luettu 30.11.2026
