# Week 1
In de eerste week hebben wij het netwerk in kaart gebracht en een netwerktekening gemaakt. Deze tekening hebben wij uitgewerkt op het whiteboard in D2.60. De netwerktekening bevat onder andere:
* Apparatuur op locaties
* VLAN's en interfaces
* IP ranges en adressen voor interfaces
* Patchinformatie

# Week 2
In de tweede week hebben wij het fysieke netwerk aangelegd en ingesteld. Tegelijkertijd hebben we een Packet Tracer bestand aangemaakt om alle veranderingen in een virtuele netwerk op te slaan. Op die manier hebben we altijd een referentie. In het midden van de tweede week kwam vanuit @Jorick het idee om het IP plan aan te passen naar een overzichtelijker plan. Dit plan heeft gezorgd voor meer overzicht maar kostte wel veel tijd. Om deze reden hebben wij de meeste services nog niet in kunnen richten in de tweede week.

# Week 3
In de derde week hebben we de services opgezet. We hebben de volgende services opgezet:
- Syslog server (10.13.5.10) | 3:00 Back-up
- Webserver met Moodle installatie (10.13.6.10)   | 2:00 Back-up
- Squid proxy server (10.13.3.10)                 | 1:00 Back-up 
- AD server (10.13.2.11)                          | 1:00 Back-up 
- DHCP server (10.13.2.10)                        | 24:00 Back-up
- Back-up server (10.13.4.10)                     | 24:00 Back-up
- Exchange server (10.13.7.10)                    | 3:00 Back-up
- File server (10.13.2.13)                        | 2:00 Back-up 
-----------------------------------------------------------------
VLANS + DHCP Scopes:

Harderwijk
- 1311: 10.13.11.0/24 R: 10.13.11.1 Exclusion: 10.13.11.1 t/m .10 
- 1312: 10.13.12.0/22 R: 10.13.12.1 Exclusion: 10.13.12.1 t/m .10
- 1319: 10.13.19.0/24 R: 10.13.19.1 Exclusion: 10.13.19.1 t/m .10      

Putten
- 1321: 10.13.21.0/24 R: 10.13.21.1 Exclusion: 10.13.21.1 t/m .10
- 1324: 10.13.24.0/22 R: 10.13.24.1 Exclusion: 10.13.24.1 t/m .10
- 1329: 10.13.29.0/24 R: 10.13.29.1 Exclusion: 10.13.29.1 t/m .10 

Nunspeet
- 1331: 10.13.31.0/24 R: 10.13.31.1 Exclusion: 10.13.31.1 t/m .10
- 1332: 10.13.32.0/22 R: 10.13.32.1 Exclusion: 10.13.32.1 t/m .10
- 1339: 10.13.39.0/24 R: 10.13.39.1 Exclusion: 10.13.39.1 t/m .10 
-----------------------------------------------------------------
SSH:
- HW-MLS 10.13.19.1
- HW-SW1 10.13.19.4
- HW-SW2 10.13.19.5
- HW-SW3 10.13.19.6
-----------------------------------------------------------------
- PUT-R1 10.13.29.1
- PUT-SW1 10.13.29.3
-----------------------------------------------------------------
- NUN-R1 10.13.39.1
- NUN-SW1 10.13.39.3
-----------------------------------------------------------------
