**A „KicsiKocsi” projekt célja egy programozható mikrokontrollerre épített, kézmozdulatokkal vezérelhető, távirányítós autó létrehozása volt. A prototípus két fő egységből áll: a távirányító (kontroller) és a jármű (központi egység). Az áramkörök mindkét egységben Arduino fejlesztőplatformokra épülnek.**

# Tartalom

1. [Távirányító](#távirányító)
  - [Felépítése, kapcsolási rajz](#a-távirányító-felépítése)
    - [Giroszkóp: MPU6050](#giroszkóp)
    - [Adóvevő: nRF24L01](#adóvevő)
  - [Áramellátás, áramköri lap](#áramellátás)
2. [Kocsi](#kocsi)

# Távirányító

A kontrollerrel kapcsolatos célkitűzéseim: kézmozdulatokkal lehessen vezérelni, a mérete ne legyen (számottevően) nagyobb annál, mint ami a tenyeremben elfér és hogy vezeték nélkül csatlakozzon a központi egységhez. 

## A távirányító felépítése

- Arduino Nano
- MPU6050 (gyorsulásmérő és giroszkóp)
- nRF24L01 (2.4GHz adóvevő modul)
- LED + 220Ohm ellenállás
- Energiaforrás: 4×AA
- (nyomógomb + 10kOhm ellenállás)

Program: [taviranyito.ino](https://github.com/theqbz/kicsikocsi/blob/master/taviranyito.ino)

![KicsiKocsi - a távirányító kapcsolási rajza](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/T%C3%A1vir%C3%A1ny%C3%ADt%C3%B3_schem.jpg)

![KicsiKocsi - a távirányító áramköre próbapanelen](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/t%C3%A1vir%C3%A1ny%C3%ADt%C3%B3_bb2.jpg)


### Giroszkóp

A mozdulatokat az MPU6050-ös gyorsulásmérő és giroszkóp modullal érzékeli a távirányító. A modul a szenzorok jeleit digitális értékekké alakítja át és az I2C protokoll segítségével kommunikál az Arduinova, ehhez SDA illetve SCL lábakat kölcsönösen csatlakoztatni szükséges. Az Arduino Nano esetében az SDA az A4-es, az SCL az A5-ös kimeneten található. A működtetéséhez szükséges az _MPU6050.h_ header fájl haszálata.

> **Valamilyen – számomra rejtélyes – okból kifolyólag a giroszkóp és a gyorsulásmérő adatokat tároló változók nevei felcserélődtek**
> valahol a modulban, vagy a hozzá megírt header fájl kódjában.
> Kísérletezés közben azt tapasztaltam, hogy a „gyroscope” és a rá utaló elnevezések helyett
> az „accelerometer”-re utaló elnevezésű változókból lehet kinyerni a szögelfordulás adatait.
> A kicsikocsi távirányítójának kódjában ezért tűnhet úgy, mintha tévesen a gyorsulásmérő adataival számolna.

Az MPU6050 modul nyers mérési adatait a tényleges felhasználása előtt korrigálni kell, a kalibráció során kapott értékekkel. Ez a `setup()` futtatásakor a kicsikocsi kontollere a `GiroOffset` függvény hívásával teszi meg.

    void GiroOffset() {
        giroszkop.setXAccelOffset(-549);
        giroszkop.setYAccelOffset(-5894);
        giroszkop.setZAccelOffset(1684);
        giroszkop.setXGyroOffset(-165);
        giroszkop.setYGyroOffset(228);
        giroszkop.setZGyroOffset(-20);
    }

A mérési adatok elemzése során megfigyeltem, hogy egy adott tengelyen történő 90 fokos elfordulást a szenzor adatainak 0-ról körülbelül abszolútértékben 15000-16000-es értékig történő felfutása jelzi.

<table>
  <tr> <td></td>                 <td><b>X</td>   <td><b>Y</td>   <td><b>Z</td></tr>
  <tr> <td><b>vízszsintesen</td> <td>0</td>      <td>0</td>      <td>15000</td></tr>
  <tr> <td><b>előre</td>         <td>15000</td>  <td>0</td>      <td>0</td></tr>
  <tr> <td><b>hátra</td>         <td>-15000</td> <td>0</td>      <td>0</td></tr>
  <tr> <td><b>balra</td>         <td>0</td>      <td>16000</td>  <td>0</td></tr>
  <tr> <td><b>jobbra</td>        <td>0</td>      <td>-16000</td> <td>0</td></tr>
</table>

A hirtelen mozdulatok ennél nagyobb értékű, pillanatnyi "kilengéseket" is produkálhatnak. Emellett a szenzor által mért értékek - tapasztalható állapotváltozás nélkül is akár több mint 400 egységnyi szórást is mutathatnak.

<table><caption>Az MPU6050 giroszkóp vízszintesen, nyugalmi állapotban mért adatainak szórása 6430 mintavétel alapján</caption>
  <tr> <td></td>           <td><b>X</td>      <td><b>Y</td>      <td><b>Z</td>      </tr>
  <tr> <td><b>átlag</td>   <td>45,738397</td> <td>-98,26301</td> <td>16336,895</td> </tr>
  <tr> <td><b>min</td>     <td>-212</td>      <td>-296</td>      <td>16016</td>     </tr>
  <tr> <td><b>max</td>     <td>264</td>       <td>140</td>       <td>16716</td>     </tr>
  <tr> <td><b>max-min</td> <td>476</td>       <td>436</td>       <td>700</td>       </tr>
  <tr> <td><b>szórás</td>  <td>59,309325</td> <td>60,786391</td> <td>91,5981</td>   </tr>
</table>

A hirtelen mozdulatok okozta kilengések szűrésére a `constrain()` függvényt használtam, amely egyszerűen "visszahúzza" a megadott intervallumba az abból kilógó adatokat. (Tehát a szélső értékeket meghaladó adatok helyére a szélső értékeket helyettesíti be.)

    int cAx = constrain(nyAx, XminNyers, XmaxNyers);
    int cAy = constrain(nyAy, YminNyers, YmaxNyers);
    int cAz = constrain(nyAz, YminNyers, YmaxNyers);

Az így konszolidált értékeket a `map()` függvénnyel transzformálom a kívánt tartományba. A tömörítéssel egyrészt csökkenthető az értékek hirtelen ingadozása, másrészt így az adatok elférnek 1 byte-on - amennyiben a kimeneti értékek 0 és 255 közé esnek. A byte változót a rádiós kapcsolattal továbbíthatjuk a központi egységre.

    csomag[0] = map(cAx, XminNyers, XmaxNyers, minSeb, maxSeb);
    csomag[1] = map(cAy, YminNyers, YmaxNyers, minSzog, maxSzog);

### Adóvevő

A kontroller vezetékek helyett rádiós kapcsolattal juttatja el a motort és a kormányt vezérlő adatokat a kocsinak. Erre a célra egy nRF24L01 típusú rádiós adóvevőt választottam. A 2,4 GHz-es sávot használó modulhoz nem szükséges külső antenna, mert azt a nyákra forrasztották. A modul az SPI interfészt használja az Arduino-val való kommunikációra. Használatához szükséges az SPI.h, RF24.h és az nRF24L01.h header fájlokra. 

*A modul 3,3 V feszültségen működik*, ezért az Arduino 3,3 voltos kimenetére kell csatlakoztatni. A működtetéséhez összesen 5 kimenetet használ az Arduino-n, az SPI interfész a 11-13 digitális pineket mindenképpen használja, emellett még két szabadon választott digitális lábat igényel. Az adóvevő, utóbbi két pin megadásával hozható létre a programban.

    RF24 radio(RfCE, RfCS);

Az Arduinora feltöltött program `setup()` részében inicializálni kell az adóvevőt majd definiálni az eszköz címét küldésre és fogadásra valamint opcionálisan beállítható például a rádió adóteljesítménye is.

    radio.begin();
    radio.openWritingPipe(cim);
    radio.setPALevel(RF24_PA_MIN);

A távirányító minden futási ciklus végén elküldi a giroszkóp feldolgozott adatait a központ felé. Ehhez *adó* módba kell kapcsolni a rádiót, majd a `write` függvény meghívásával a megadott adatcsomagot el lehet küldeni.

    radio.stopListening();
    radio.write(&csomag, sizeof(csomag));

A `stopListening()` függvényt - amennyiben a rádió egyáltalán nem fogad adatokat - elegendő lenne egyszer meghívni, például a `setup()`-ban.

## Áramellátás

A KicsiKocsi kontrollere a prototípusban 4 db AA ceruzaelemről, tehát 6 V feszültségről működik. Az elemek egy kapcsolóval ellátott dobozban vannak, amely a panelre forrasztott lábakhoz csatlakozik. Az áramkört alkotó elemeket az Arduino Nano-val együtt egy prototípus nyáklapra forrasztottam, hogy használat közben ne kelljen vigyázni a rögzítetlen szenzorokra és vezetékekre.

## További fejlesztési lehetőségek

A távirányító paneljén található még egy LED fényforrás illetve a bemeneti csatlakozók mellett még két csatlakozási lehetőség. Jelenleg egyik sincs aktívan használatban. Arra szolgálnak, hogy később egy nyomógombot lehessen szerelni a prototípusra - ahogy az egyébként a fenti kapcsolási rajzon is látható. A tervek szerint az autó csak akkor hajtaná végre a távirányító utasításait, ha a gomb le van nyomva.

Jelenleg a távirányítóval tett miden mozdulat vezérlésként értelmeződik a központi egységben. Ugyanakkor kényelmesebb lehet a használat, ha az ember időnként például leengedheti a kezét anélkül, hogy azzal az autót mozgásba hozná. Ilyenkor elegendő csak a gombot felengedni és a kontroller máris inaktívvá válik, miközben bekapcsolt állapotban marad.

# Kocsi

A központi egységgel kapcsolatban az alábbi célkitűzéseket fogalmaztam meg: a fizikai, mechanikai megvalósítás minél egyszerűbb legyen (ne kelljen például differenciálművet építeni), valamilyen módon kommunikáljon a felhasználóval, továbbá, hogy ne csak a motorokat vezérelje a távirányító utasításai alapján hanem önmaga is érzékelje a környezetét.

## A kocsi felépítése

A kocsi áramköre megvalósítható lett volna egyetlen Arduino használatával is de azért, hogy kitapasztaljam, hogyan lehet két Arduino közvetlen kommunikációját megvalósítani (pl. rádiós jeladó nélkül) két alegységre bontottam: az egyik a "lokátor alegység" a másik a "központi alegység".

- Arduino Nano (központi alegység)
- Arduino UNO R3 (lokátor alegység)
- nRF24L01 (2.4GHz adóvevő modul)
- HC-SR04 ×2 (ultrahangos távolságérzékelő)
- L293DNE (H híd, motor vezérlő)
- SM-S2309S (szervó motor)
- RM-17 (áttételes DC motor)
- Energiaforrások: 4×AA az áramkörhöz, 9V a DC motorhoz

A központi alegység forráskódja: [KpMotor.ino](https://github.com/theqbz/kicsikocsi/blob/master/KpMotor.ino)<br />
A lokátor alegység forráskódja: [KpLokator.ino](https://github.com/theqbz/kicsikocsi/blob/master/KpLokator.ino) + [Lokator.h](https://github.com/theqbz/kicsikocsi/blob/master/Lokator.h)

![KicsiKocsi - a központi egység kapcsolási rajza](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/%C3%9AjK%C3%B6zpont_schem.png)

![KicsiKocsi - a központi egység áramköre próbapanelen](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/k%C3%B6zpont_bb.jpg)

Az alváz felépítéséhez, játékboltokban kapható egyszerű fém építőjáték elemeit használtam fel.

![KicsiKocsi - fém építőjáték az alvázhoz](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/f%C3%A9m%C3%A9p%C3%ADt%C5%91.jpg)

## Lokátor

A kocsi lokátor részébe delegáltam azt a feladatot, hogy a jármű érzékelje a környezetében lévő akadályokat. A lokátor adatai alapján a központi egység felülbírálhatja a távirányítótól érkező utasításokat, hogy ne menjen neki az akadályoknak. A lokátort egy Arduino UNO R3 mikrokontroller vezérli.

A távolság méréséhez elől és hátul egy-egy HC-SR04 típusú ultrahangos szenzort használtam. A szenzor működésének lényege, hogy visszahallgatja az általa keltett rövid hangimpulzusokat és méri, hogy mennyi idő telt el a kibocsátás és a visszhang között. A mért adatból a hang terjedési sebességének ismeretében meghatározható a szenzor előtt lévő szilárd tárgy távolsága.

A mérés folyamata a prototípus kódjában a `Lokátor` objektum `meres()` függvényének hívásával zajlik:

    long Lokator::meres() {
        if (meresekSzama < OSSZES_MINTAVETEL) meresekSzama++;
        digitalWrite(_triggerPin, LOW);
        delayMicroseconds(2);
        digitalWrite(_triggerPin, HIGH);
        delayMicroseconds(10);
        digitalWrite(_triggerPin, LOW);
        return pulseIn(_echoPin, HIGH);
    }

A szenzorral való kísérletezés közben azt tapasztaltam, hogy időnként egy-egy kiugró érték kerül a mérési adatok közé. A mérési hibák kiküszöbölésére a lokátor folyamatosan mozgóátlagot számol a begyűjtött adatokból. Az, hogy visszamenőleg hány értéket vegyen figyelembe az átlagszámításnál, a `OSSZES_MINTAVETEL` állandóval lehet definiálni. Ezt az értéket a felhasználók nem tudják módosítani.

    long Lokator::atlagSzamitasa()
    {
        meresekEredmenye[meresID] = meres();
        if (meresID + 1 < OSSZES_MINTAVETEL) meresID++;
        else meresID = 0;
        long meresekAtlaga = 0.0;
        for (int i = 0; i < meresekSzama; i++) meresekAtlaga += meresekEredmenye[i];
        meresekAtlaga /= meresekSzama;
        return meresekAtlaga;
    }

