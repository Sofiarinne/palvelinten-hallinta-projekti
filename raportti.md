# Tietoturva asetusten automatisointi ansiblella

Tässä raportissa käydään läpi Jemiman ja Sofian Palvelinten hallinta -kurssin miniprojektin toteutusta ja tuotosta.

Projektin aiheena on automatisoida ansiblella muutamia tärkeitä tietoturva asetuksia Debian 13-virtuaalikoneelle. Teimme tämän yhteistyössä gitin välityksellä.

## Virtuaalikoneiden asennus

Ensin asensimme itsellemme uudet Debian 13-virtuaalikoneet, jotta saimme työalustaksi tyhjät pohjat. Tähän käytimme ohjeena Punnalan raporttia 
(https://github.com/punnalathomas/linux-course/blob/main/h1-installing-linux.md).

Asennuksen yhteydessä loimme sudo käyttäjät. Asensimme koneille tarvittavat työkalut: gitin, ansiblen, micron ja treen. Teimme ssh-avaimet, jotka linkitimme GitHubeihimme
ja kloonasimme repositorion koneisiimme. 

Kloonauksen yhteydessä koneillemme tuli automaattisesti palvelinten-hallinta-projekti -niminen kansio, jonka sisään loimme ansible -kansion, jonka 
sisään aloimme työstämään projektia.

<img width="206" height="126" alt="kuva" src="https://github.com/user-attachments/assets/9f48b282-0297-423f-ac1a-7d11fd14ce78" />
