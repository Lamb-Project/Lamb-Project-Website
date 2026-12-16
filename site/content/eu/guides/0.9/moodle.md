---
title: "Konektatu LAMB eta Moodle"
description: "Konfiguratu ikastaroko esteka eta erabaki bereizita irakasleek Moodleko datuak LEGATUSekin erabil ditzaketen."
translationKey: v09-moodle
weight: 120
---

Erabili Moodleko kanpoko tresna estandarra ikastarorako. Aukerako konektoreak irakaslearen Moodle kontua erabiltzeko aukera ematen dio LEGATUSi. LTI jarduerak konektorerik gabe funtzionatzen du. Ez da aparteko pluginik instalatu behar Moodlen.

## 1. Erregistratu kanpoko tresna {#activity}

Moodleko gunearen kudeaketan, bilatu kanpoko tresnen kudeaketa eta konfiguratu tresna eskuz. Eman izen argia, adibidez «LAMB ikastaroko jarduera», eta jarri ikastaro pilotuan erabilgarri.

- **LTI 1.3.** Jarraitu [bi plataformetako erregistroari](/eu/guides/0.9/lti/#register). Moodlen, erabili gako publikoen multzoaren URLa. Kopiatu Moodleko plataformaren datuak LAMBen, inplementazioaren IDa barne.
- **LTI 1.1.** Sartu `/lamb/v1/lti/launch` amaiera duen URL publikoa eta [kontsumitzailearen gako orokorra eta jatorrizko sekretua](/eu/guides/0.9/first-administration/#activity). Ezkutatutako balioak ez du sekretu gisa balio.

## 2. Probatu esteka bera bitan {#check}

1. Irakasle gisa, aktibatu edizioa. Gehitu kanpoko tresna, hautatu konfiguratutako LAMB tresna eta gorde. Ireki eta [konfiguratu txata](/eu/guides/0.9/publishing/).
2. Erabili ikasle gisa matrikulatutako bigarren kontu bat, ireki esteka, irakurri oharra eta sartu. Moodle barruan agertzen bada, ireki txata eskainitako fitxan. Bidali galdera, irten eta ireki berriro Moodleko jarduera bera. Bilatu elkarrizketa.

{{< capture src="/en/guides/0.9/img/moodle-entry.png" alt="Moodlek LAMBen oharra erakusten du Classroom jardueran." caption="Moodle 4.5en probatua, ikasle-kontu bereizi batekin." >}}

## Egiaztatu kalifikazioen itzulera {#grade-return}

[Gainbegiratutako ebaluaziorako](/eu/guides/0.9/supervised-assessment/), gaitu kalifikazioak Moodleko jardueran eta baimendu tresnari horiek bidaltzea. LTI 1.3k kalifikazio-zerbitzua eta dagokion zutabea behar ditu. LTI 1.1ek Outcomes erabiltzen du. Egin probako entrega bat eta egiaztatu kalifikazio-liburua irakasleak nota argitaratu ondoren.

## Aukeran · Konektatu irakaslearen Moodle kontua {#connector}

**Administratzailea.** Onartu lehenik ikastaroko edukiak, izenak barne, jaso ditzaketen ereduak eta zerbitzuak. Konfiguratu [zifratze-gako bereizia eta Moodleren mugikorretarako zerbitzua](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/moodle-connector.md). Gaitu konektorea erakundean Moodleren HTTPS helbide zehatzarekin. Hasi irakurtzeko soilik moduan. Foroetan idazteko eta kalifikazioak aldatzeko, berariazko baimenak eta onespena behar dira.

**Irakaslea.** Ireki **Moodle** Creator aplikazioan. Erabili mugikorretarako zerbitzuko zure tokena edo jarraitu QR bidez automatikoki sartzeko argibideei. Gorde pribatuan tokena, QR kodea eta tokiko komandoa. Egiaztatu kontua eta ikastaro-zerrenda. Eskatu [LEGATUSi](/eu/guides/0.9/legatus/) probako ikastaro bateko karpeta baten edukia zerrendatzeko ezer inportatu aurretik. LAMBen deskonektatzean gordetako kredentziala kentzen da. Tokena agerian geratu bada, baliogabetu Moodlen.
