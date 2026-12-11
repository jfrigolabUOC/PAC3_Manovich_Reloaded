# PAC3: Manovich Reloaded

### Del món fotografiat al món generat: GeoGuessr i Genie 3

**Autor:** Joel Frigola Bondarev
**Assignatura:** Cultura digital · Grau de Multimèdia (UOC)
**Data:** desembre de 2026

---

## Índex

1. [Plantejament](#plantejament)
2. [Cas 1: GeoGuessr, l'híbrid d'un híbrid](#cas-1-geoguessr-lhíbrid-dun-híbrid)
3. [Cas 2: Genie 3, el vídeo que es pot jugar](#cas-2-genie-3-el-vídeo-que-es-pot-jugar)
4. [Reflexió final: del món fotografiat al món generat](#reflexió-final-del-món-fotografiat-al-món-generat)
5. [Referències](#referències)

---

## Plantejament

Quan vaig llegir *El software toma el mando* (Manovich, 2013), la idea que més em va quedar és que, un cop dins l'ordinador, els mitjans deixen de ser coses separades. La fotografia, el cinema o un mapa passen a ser dades que el programari pot tractar igual, i per tant es poden barrejar. Manovich ho anomena **remesclabilitat profunda**. Tal com jo ho entenc, vol dir que la barreja no es fa per sobre, enganxant una cosa al costat de l'altra, sinó a dins, a nivell de les tècniques.

Per això crec que és important la diferència que fa entre multimèdia i hibridació. Una notícia amb text, fotos i un vídeo de YouTube és **multimèdia**: tot està junt, però cada cosa continua sent el que era. En canvi, un **híbrid** és quan la barreja dona lloc a una cosa nova, una mena de nova "espècie" que no es pot explicar només sumant les parts.

En aquest assaig proposo dos casos que, al meu parer, podrien entrar en una segona edició del llibre. El primer, **GeoGuessr**, converteix en joc fotografies del món real. El segon, **Genie 3**, crea mons que no existeixen. Penso que junts ensenyen fins on ha arribat la hibridació des del 2013.

---

## Cas 1: GeoGuessr, l'híbrid d'un híbrid

![Partida de GeoGuessr](img/geoguessr.png)
*Una partida de GeoGuessr: Street View, el mapa per marcar la resposta i el marcador de rondes. Captura pròpia.*

### Què és

GeoGuessr és un joc que va crear el desenvolupador suec Anton Wallén i que va sortir el maig de 2013 (Wikipedia, 2026). La idea és molt simple: apareixes en una imatge de Google Street View d'algun lloc del món i has de marcar en un mapa on creus que ets. Com més a prop, més punts.

🔗 Web oficial: [geoguessr.com](https://www.geoguessr.com)

### Quins mitjans s'hibriden

| Mitjà | Què hi aporta |
|---|---|
| Fotografia | Les imatges panoràmiques de 360° de Street View |
| Cartografia | El mapa on marques la resposta |
| Videojoc | Rondes, punts, temps límit, rànquings i partides en línia |
| Concurs | Preguntes de geografia, des que el 2022 van comprar el web Seterra |
| Esport i *streaming* | Tornejos oficials retransmesos en directe des del 2023 |

### Amb les ulleres de Manovich

Manovich posa Google Earth com a exemple d'híbrid, perquè barreja el mapa amb fotos de satèl·lit, 3D i navegació. El que em sembla interessant de GeoGuessr és que agafa Street View, que ja era un híbrid, i hi afegeix una cosa més: les regles d'un joc. Per això dic que és un **híbrid d'un híbrid**.

Les imatges són exactament les mateixes que a Google Maps, però fan una funció totalment diferent. A Maps una foto de Street View serveix per saber com és un carrer abans d'anar-hi. A GeoGuessr aquella mateixa foto és un enigma. Per mi aquí es veu molt clar el que Manovich vol dir amb la remesclabilitat: el joc no ha fet ni una sola foto, només agafa dades que ja existien a través de l'API de Google Maps i les fa servir per a una altra cosa. De fet, Wallén el va programar en unes dues setmanes (Wikipedia, 2026).

I d'aquesta barreja surt una cosa que no tenia ni el mapa ni la foto: una nova manera de mirar el món. Els jugadors aprenen a reconèixer alfabets, matrícules, senyals, per quin costat es circula o quin tipus de plantes hi ha. Fins i tot es fixen en detalls del mateix mitjà, com la càmera o el cotxe que va fer les fotos en cada país. Penso que això és molt "manovichià", perquè el programari, que normalment no veiem, passa a ser part del contingut.

![Resultat d'una ronda de GeoGuessr a Corea del Sud](img/geoguessr-resultat.png)
*Resultat d'una ronda jugant jo mateix: era a Corea del Sud. El mateix joc et dona la pista per reconèixer-ho, els cercles grans de l'alfabet coreà. Captura pròpia.*

També hi ha els modes de joc. En el clàssic et pots moure i sembla un videojoc d'exploració, però en el mode *NMPZ* (*No Move, Pan or Zoom*) només veus una imatge quieta i torna a ser gairebé una fotografia. Amb les mateixes dades, el programari decideix quin mitjà estàs fent servir.

L'últim pas és que GeoGuessr ja no només es juga, també es mira. Des del 2023 té un Mundial oficial (Euronews, 2025), i el de 2025 a Copenhaguen va arribar a 363.415 espectadors alhora (Lynch, 2025). Per això crec que GeoGuessr demostra que la hibridació no s'acaba mai: un híbrid pot acabar sent la base d'un altre.

---

## Cas 2: Genie 3, el vídeo que es pot jugar

[![Genie 3 al web de Google DeepMind](img/genie3.png)](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/)
*Clica la imatge per veure els vídeos de demostració al web de Google DeepMind.*

### Què és

Genie 3 és un "model de món" que Google DeepMind va presentar l'agost de 2025. Només amb una descripció escrita, crea un entorn que pots recórrer en temps real, a 24 fotogrames per segon i en 720p, i que es manté coherent durant uns minuts (Parker-Holder i Fruchter, 2025). Més tard, Google l'ha començat a obrir al públic amb **Project Genie**, un prototip web per crear i explorar mons propis (Google, s. d.).

### Quins mitjans s'hibriden

| Mitjà | Què hi aporta |
|---|---|
| Text | La descripció (*prompt*) que crea el món |
| Vídeo generatiu | La imatge en moviment realista |
| Videojoc | El control i la interacció en temps real |
| Simulació física | Com es comporten l'aigua, la llum o els objectes |
| Guió en directe | Els *promptable world events*, canvis al món mentre jugues |

### Amb les ulleres de Manovich

En un videojoc normal, el que veus a la pantalla surt d'un model 3D: hi ha una geometria, unes textures i un motor que ho dibuixa tot. A Genie 3 no hi ha res d'això. Cada fotograma es genera a partir dels anteriors i del que fa l'usuari (Parker-Holder i Fruchter, 2025). És a dir, és un vídeo que es comporta com un videojoc.

Tal com jo ho llegeixo, Manovich explica que el programari primer imita els mitjans d'abans i després els comença a barrejar fins que surten mitjans nous. Genie 3 em sembla un pas més en aquesta línia, perquè no imita la càmera de cinema i el motor de joc per separat, sinó que fa les dues coses alhora amb un sol model. La imatge ja no està gravada, com al cinema, ni modelada, com al 3D. Està **predita**.

D'aquí surt una cosa nova: pots canviar el món mentre hi ets a dins. Amb els *promptable world events* pots afegir coses escrivint-les en plena partida, i en una demostració van fer aparèixer un ramat de cérvols en una escena d'esquí (Engadget, 2025). Penso que aquí es barregen tres papers que abans estaven ben separats: qui crea, qui mira i qui juga.

Ho relaciono també amb la idea de **metamitjà**, que Manovich agafa d'Alan Kay i Adele Goldberg (1977): l'ordinador com un mitjà que pot fer de tots els altres. Per mi Genie 3 és potser l'exemple més literal d'això, perquè un sol sistema fa de càmera, de decorat, de motor de joc i de guionista.

Això sí, encara té límits clars. La coherència només dura uns minuts i, de moment, Google DeepMind el presenta sobretot com una eina per entrenar agents d'IA. M'ha cridat l'atenció que un mitjà nou estigui pensat, abans que per a les persones, per a les màquines.

---

## Reflexió final: del món fotografiat al món generat

Els dos casos converteixen la imatge en un espai que es pot explorar, però des de punts totalment oposats. GeoGuessr només funciona si les fotos són **reals**, perquè tot el joc es basa que cada imatge és d'un lloc que existeix. Genie 3, en canvi, crea imatges que **no són de cap lloc**, per molt reals que semblin.

I aquí veig una contradicció. Com més s'assemblin les imatges generades a les fotografies, menys ens podrem fiar que una imatge demostra que un lloc existeix, que és justament la base de GeoGuessr. El mateix procés, la hibridació, crea mitjans que depenen que la imatge sigui veritat i mitjans que fan dubtar de si ho és.

Si Manovich escrivís ara la segona edició, penso que hauria d'ampliar la idea de remesclabilitat. El 2013 parlava de programes que barrejaven tècniques de diferents mitjans. Avui, models com Genie 3 barregen tota la cultura visual amb què s'han entrenat. Per això crec que la pregunta ja no és només quins mitjans es barregen, sinó d'on surten les imatges que estem barrejant.

---

## Referències

Engadget (2025). «Google DeepMind's Genie 3 can dynamically alter the state of its simulated worlds» [en línia]. *Engadget*. [Data de consulta: 10 de desembre de 2026]. <https://www.engadget.com/ai/google-deepminds-genie-3-can-dynamically-alter-the-state-of-its-simulated-worlds-140052124.html>

Euronews (2025, 30 d'agost). «Everything you need to know about the GeoGuessr World Championships 2025» [en línia]. *Euronews*. [Data de consulta: 10 de desembre de 2026]. <https://www.euronews.com/2025/08/30/everything-you-need-to-know-about-the-geoguessr-world-championships-2025>

Google (s. d.). «Project Genie: Experimenting with infinite, interactive worlds» [en línia]. *The Keyword*. [Data de consulta: 10 de desembre de 2026]. <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/>

Kay, A.; Goldberg, A. (1977). «Personal Dynamic Media». *Computer* (vol. 10, núm. 3, pàg. 31-41).

Lynch, K. (2025, 2 de setembre). «GeoGuessr World Cup 2025 sets new viewership record» [en línia]. *Esports News UK*. [Data de consulta: 10 de desembre de 2026]. <https://esports-news.co.uk/?p=160391>

Manovich, L. (2013). *El software toma el mando*. Barcelona: Editorial UOC.

Parker-Holder, J.; Fruchter, S. (2025, 5 d'agost). «Genie 3: A new frontier for world models» [en línia]. *Google DeepMind Blog*. [Data de consulta: 10 de desembre de 2026]. <https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/>

Wikipedia (2026). «GeoGuessr» [en línia]. *Wikipedia, the free encyclopedia*. [Data de consulta: 10 de desembre de 2026]. <https://en.wikipedia.org/wiki/GeoGuessr>

---

## Llicència

[![Llicència Creative Commons](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/deed.ca)

Aquest document de Joel Frigola Bondarev està subjecte a una llicència [Creative Commons Reconeixement-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.ca). Les imatges i els vídeos enllaçats pertanyen als seus autors respectius.
