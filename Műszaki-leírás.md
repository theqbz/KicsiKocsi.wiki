**A „KicsiKocsi” projekt célja egy programozható mikrokontrollerre épített, kézmozdulatokkal vezérelhető, távirányítós autó létrehozása volt. A prototípus két fő egységből áll: a távirányító (kontroller) és a jármű (központi egység). Az áramkörök mindkét egységben Arduino fejlesztőplatformokra épülnek.**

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

A mozdulatokat az MPU6050-ös gyorsulásmérő és giroszkóp modullal érzékeli a távirányító. A modul a szenzorok jeleit digitális értékekké alakítja át amit az I2C protokoll segítségével lehet kiolvasni. I2C kommunikációhoz az Arduino és a modul SDA illetve SCL lábait kölcsönösen csatlakoztatni szükséges. Az Arduino Nano esetében az SDA az A4-es, az SCL az A5-ös kimeneten található. A működtetéséhez szükséges az _MPU6050.h_ header fájl használata.

> A távirányító programjában úgy tűnhet, mintha tévesen a gyorsulásmérő adataival számolna a giroszkóp helyett. Sajnos az MPU6050 implementációjában (vagy a szenzorban?) felcserélődött a két változó értéke - lásd a dokumentáció végén "A fejlesztés során felmerült problémák" részben.

Az MPU6050 modul nyers mérési adatait a tényleges felhasználása előtt korrigálni kell, a kalibráció során kapott értékekkel. Ez a `setup()` futtatásakor a KicsiKocsi kontrollere a `GiroOffset()` hívásával teszi meg.

    void GiroOffset() {
        giroszkop.setXAccelOffset(-549);
        giroszkop.setYAccelOffset(-5894);
        giroszkop.setZAccelOffset(1684);
        giroszkop.setXGyroOffset(-165);
        giroszkop.setYGyroOffset(228);
        giroszkop.setZGyroOffset(-20);
    }

A mérési adatok elemzése során megfigyeltem, hogy egy adott tengelyen történő 90 fokos elfordulás közben a szenzor adatai 0-ról körülbelül (abszolútértékben) 15000-16000-es értékig futnak fel.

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

Az így konszolidált értékeket a `map()` függvénnyel transzformálom a kívánt tartományba. A tömörítéssel egyrészt csökkenthető az értékek ingadozása, amit az adatok szórása okoz, másrészt így az adatok elférnek 1 byte-on - amennyiben a `map()` kimeneti értékeit 0 és 255 között határozzuk meg. A byte változót a rádiós kapcsolattal továbbíthatjuk a központi egységre.

    csomag[0] = map(cAx, XminNyers, XmaxNyers, minSeb, maxSeb);
    csomag[1] = map(cAy, YminNyers, YmaxNyers, minSzog, maxSzog);

### Adóvevő

A kontroller vezetékek helyett rádiós kapcsolattal juttatja el a motort és a kormányt vezérlő adatokat a kocsinak. Erre a célra egy nRF24L01 típusú rádiós adóvevőt választottam. A 2,4 GHz-es sávot használó modulhoz nem szükséges külső antenna, mert azt a nyákra forrasztották. A modul az SPI interfészt használja az Arduino-val való kommunikációra. Használatához szükség van az SPI.h, RF24.h és az nRF24L01.h header fájlokra. 

*A modul 3,3 V feszültségen működik*, ezért az Arduino 3,3 voltos kimenetére kell csatlakoztatni. A működtetéséhez összesen 5 kimenetet használ az Arduino-n, az SPI interfész a 11-13 digitális pineket mindenképpen használja, emellett még két szabadon választott digitális lábat igényel. Az adóvevő objektum, utóbbi két pin megadásával hozható létre a programban.

    RF24 radio(RfCE, RfCS);

Az Arduinora feltöltött program `setup()` részében inicializálni kell az adóvevőt majd definiálni az eszköz címét küldésre és fogadásra valamint opcionálisan beállítható például a rádió adóteljesítménye is.

    radio.begin();
    radio.openWritingPipe(cim);
    radio.setPALevel(RF24_PA_MIN);

A távirányító minden futási ciklus végén elküldi a giroszkóp feldolgozott adatait a központ felé. Ehhez *adó* módba kell kapcsolni a rádiót, majd a `write` függvény meghívásával a megadott adatcsomagot el lehet küldeni.

    radio.stopListening();
    radio.write(&csomag, sizeof(csomag));

A `stopListening()`-et - amennyiben a rádió egyáltalán nem fogad adatokat - elegendő lenne egyszer meghívni, például a `setup()`-ban.

## Áramellátás

A KicsiKocsi kontrollere a prototípusban 4 db AA ceruzaelemről, tehát 6 V feszültségről működik. Az elemek egy kapcsolóval ellátott dobozban vannak, amely a panelre forrasztott lábakhoz csatlakozik. Az áramkört alkotó elemeket az Arduino Nano-val együtt egy prototípus nyáklapra forrasztottam, hogy használat közben ne kelljen vigyázni a rögzítetlen szenzorokra és vezetékekre.

![KicsiKocsi - a távirányító](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/kicsikocsi3.jpg)

## További fejlesztési lehetőségek

A távirányító paneljén található még egy LED fényforrás illetve a bemeneti csatlakozók mellett még két csatlakozási lehetőség. Jelenleg egyik sincs aktívan használatban. A LED segítségével jelzéseket kaphatna a felhasználó, a csatlakozók pedig arra szolgálnak, hogy később egy nyomógombot lehessen szerelni a prototípusra - ahogy az egyébként a fenti kapcsolási rajzon is látható. A tervek szerint az autó csak akkor hajtaná végre a távirányító utasításait, ha a gomb le van nyomva.

Jelenleg a távirányítóval tett miden mozdulat vezérlésként értelmeződik a központi egységben. Ugyanakkor kényelmesebb lehet a használat, ha az ember időnként például leengedheti a kezét anélkül, hogy azzal az autót mozgásba hozná. Ilyenkor elegendő csak a gombot felengedni, hogy a kontroller inaktívvá váljon, miközben bekapcsolt állapotban maradhat.

# Kocsi

A központi egységgel kapcsolatban az alábbi célkitűzéseket fogalmaztam meg: a fizikai, mechanikai megvalósítás minél egyszerűbb legyen (ne kelljen például differenciálművet építeni), valamilyen módon kommunikáljon a felhasználóval, továbbá, hogy ne csak a motorokat vezérelje a távirányító utasításai alapján hanem önmaga is érzékelje a környezetét.

## A kocsi felépítése

A kocsi áramköre megvalósítható lett volna egyetlen Arduino használatával is de azért, hogy kitapasztaljam, hogyan lehet két Arduino közvetlen kommunikációját megvalósítani (pl. rádiós jeladó nélkül) két alegységre bontottam: az egyik a "lokátor alegység" a másik a "központi alegység".

**Lokátor alegység:**
- Arduino UNO R3
- HC-SR04 ×2 (ultrahangos távolságérzékelő)

**Központi alegység:**
- Arduino Nano (központi alegység)
- nRF24L01 (2.4GHz adóvevő modul)
- L293DNE (H híd, motor vezérlő)
- SM-S2309S (szervó motor)
- RM-17 (áttételes DC motor)

- Energiaforrások: 4×AA a két egység áramköreihez és 9V a DC motorhoz

A központi alegység programja: [KpMotor.ino](https://github.com/theqbz/kicsikocsi/blob/master/KpMotor.ino)<br />
A lokátor alegység programja: [KpLokator.ino](https://github.com/theqbz/kicsikocsi/blob/master/KpLokator.ino) + [Lokator.h](https://github.com/theqbz/kicsikocsi/blob/master/Lokator.h)

![KicsiKocsi - a központi egység kapcsolási rajza](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/%C3%9AjK%C3%B6zpont_schem.png)

![KicsiKocsi - a központi egység áramköre próbapanelen](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/k%C3%B6zpont_bb.jpg)

## Lokátor alegység

A kocsi lokátor részébe delegáltam azt a feladatot, hogy a jármű érzékelje a környezetében lévő akadályokat. A lokátor adatai alapján a központi egység felülbírálhatja a távirányítótól érkező utasításokat, hogy ne menjen neki az akadályoknak. A lokátort egy Arduino UNO R3 mikrokontroller vezérli, amely I2C protokollon, *slave* módban csatlakozik a központi alegységhez. 

### A lokátor működésének logikája

A lokátor alegység passzívan várakozik a központi alegységtől érkező kérésre. Kérés esetén válaszként elküldi az első és hátsó távolságmérők átlagolt adataiból, centiméterbe átszámolt értékeket, az alábbi lépések végrehajtásával:
  1. Egy mérést végez az ultrahangos szenzorral.
  2. A mérés eredményét egy tömbben tárolja. A tömb mérete megegyezik a mozgóátlag kiszámításához szükséges adatok számával. (Ha az utolsó 3 adatból számolja, akkor a tömb mérete 3.)
  3. A tömb indexét minden méréskor lépteti, hogy a friss eredménnyel a legrégebbit írja felül. (Az indexet körbe-körbe lépteti, így a tömbben mindig a legfrissebb értékek találhatók.)
  4. A tömbben lévő adatokból átlagot számít.
  5. Az átlagból távolságot számít.

A távolság méréséhez elől és hátul egy-egy HC-SR04 típusú ultrahangos szenzort használtam. A szenzor működésének lényege, hogy visszahallgatja az általa keltett rövid hangimpulzusokat és méri, hogy mennyi idő telt el a kibocsátás és a visszhang között. A mért adatból a hang terjedési sebességének ismeretében meghatározható a szenzor előtt lévő szilárd tárgy távolsága a `<mért adat> * 0.034 / 2` képlettel. (Az s = v * t összefüggés alapján)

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

A szenzorral való kísérletezés közben azt tapasztaltam, hogy időnként egy-egy kiugró érték kerül a mérési adatok közé. Ezen "tüskék" kisimítása érdekében a lokátor mozgóátlagot számol a begyűjtött adatokból. Az, hogy visszamenőleg hány értéket vegyen figyelembe az átlag kiszámításnál, a `OSSZES_MINTAVETEL` állandóval lehet definiálni. Ezt az értéket a felhasználók nem tudják módosítani. A KicsiKocsi prototípusban 3 mintából számít átlagot a program.

    long Lokator::atlagSzamitasa() {
        meresekEredmenye[meresID] = meres();
        if (meresID + 1 < OSSZES_MINTAVETEL) meresID++;
        else meresID = 0;
        long meresekAtlaga = 0.0;
        for (int i = 0; i < meresekSzama; i++) meresekAtlaga += meresekEredmenye[i];
        meresekAtlaga /= meresekSzama;
        return meresekAtlaga;
    }

Az átlagból a program a `getTavolsag()` függvényben kiszámolja az adott irányban található legközelebbi tárgy távolságát. Ez a szubrutin akkor fut le, amikor a központi alegység adatot kér a lokátor alegységtől.

    int Lokator::getTavolsag() {
        return int(atlagSzamitasa() * 0.034 / 2);
    }

### Az I2C busz működése a Lokátorban

A két Arduino közötti kommunikációhoz szükséges a `Wire.h` header fájl használata. A Lokátorra feltöltött program `setup()` részében előbb inicializálni kell az I2C buszt. Ehhez a slave módban futó Arduinonak adni kell egy címet (jelen esetben `0x02`), amelynek segítségével a master "hívhatja". Ezután definiálni kell az eseménykezelő rutinokat azaz, hogy milyen eljárások induljanak el amikor a master adatot küld vagy adatot kér.

    Wire.begin(0x02);
    Wire.onReceive(adatokFogadasa);
    Wire.onRequest(adatokKuldese);

Adatok fogadására ebben a prototípusban nem kerül sor, a küldés viszont a kocsi központi egységének minden ciklusában megtörténik egyszer. Utóbbihoz a `Wire.write()` függvény használatos.


    void adatokKuldese() {
        kuldottAdatok[0] = elso.getTavolsag();
        kuldottAdatok[1] = hatso.getTavolsag();
        Wire.write(kuldottAdatok, sizeof(kuldottAdatok));
    }

> Az Arduino programjának `loop()` részében ebben az esetben nincs szükség különösebben semmire, a prototípus viszont tartalmaz egy egyszerű időmérőt, amit a fejlesztés során használtam annak mérésére, hogy tudjam milyen sebességgel fut a program.

## Központi alegység

A központi alegység végzi a motorok vezérlését a távirányítóból és a lokátor alegységből beérkező adatok alapján továbbá ez valósítja meg a felhasználóval való kezdetleges kommunikációt is. Az alegységet egy Arduino Nano működteti.

### A központi alegység működésének logikája

Az alegység minden ciklusban megmozdítja az autót a felhasználó utasításának megfelelően, amennyiben a távirányító online van és nincs akadály abban az irányban, amerre mennie kellene. Ha a két feltétel teljesül elfordítja a kormányt és az iránynak megfelelően be- illetve kikapcsolja a motorvezérlő IC megfelelő lábait majd a meghatározott sebességgel indítja a motort.

A távirányító online állapotát a rádiós adóvevő `radio.available()` függvényének visszatérési értéke mutatja meg. A központi alegység offline állapotúnak tekinti a kontrollert amennyiben egy meghatározott számú cikluson át egyszer sem kap adatot. Azt, hogy hány cikluson át várakozik adatra a központi alegység, a `TIMEOUT` állandó tárolja. A prototípusban ez az érték 100-ra van állítva, ami körülbelül 8 másodpercnyi várakozást jelent.

Minden alkalommal, amikor kapcsolat nélkül eltelik a megadott számú ciklus a `nincsKapcsolat()` szubrutin hívásával a kocsi jelzést küld a használójának.

    void nincsKapcsolat() {
        tone(PIEZZO, 1000, 40);
        delay(100);
        tone(PIEZZO, 880, 20);
        delay(100);
        tone(PIEZZO, 880, 20);
        kontrollerOnline = false;
        kontrollerOfflineTimer = 0;
    }

A jelzést az Arduino-hoz csatlakoztatott piezzo hangkelővel (csipogó) adja le, amely a `tone()` eljárással használható. Az offline állapotot egy 1000 majd két 880 hertzes hang jelzi. Ha a távirányító online állapotba kerül az alegység a `lettKapcsolat()` szubrutin egyszeri hívásával ad visszajelzést.

    void lettKapcsolat() {
        tone(PIEZZO, 880, 40);
        delay(250);
        tone(PIEZZO, 1760, 40);
        kontrollerOnline = true;
    }

### Mozgás

A prototípus kormányát egy SM-S2309S típusú szervomotor kezeli. A szervomotor használatához szükséges a `Servo.h` header fájl. A programban előbb egy servo objektumot kell létrehozni, majd meg kell adni, hogy az Arduino melyik lábán küldheti a motort vezérlő jelet. (Egyetlen szervomotor még az Arduino 5 voltos feszültségéről is működtethető de az áramkör védelme érdekében egy plusz kapacitást is beépítettem.)

A kereket egy RM-17 típusú egyenáramú áttételes modell motor hajtja. Ezt egy különálló 9 voltos elem látja el feszültséggel. A vezérlés egy L293DNE motorvezérlő H híd segítségével történik. A haladás sebessége PWM-mel szabályozható. A H híd Enable lábára, az `analogWrite()` eljárással küldött impulzusok szélességének függvényében változik a motor forgási sebessége.

Az Arduino programjának `loop()` részében semmi más nem történik, mint a `mozgas()` szubrutin hívása, amely előbb lekérdezi a lokátor alegységtől a távolság értékeket majd eltárolja a kontroller által küldött adatokat ami alapján előbb a kormányt állítja végül bekapcsolja a motort.

    void mozgas() {
        lokatorOlvasasa();
        kontrollerOlvasasa();
        kormany.write(kontrollerKormany);
        analogWrite(MOTOR_ENABLE, sebessegSzamitasa());
    }

A `sebessegSzamitasa()` függvény először ellenőrzi a kontroller online állapotát. *(És amennyiben a további fejlesztéssel kerül rá gomb, azt is, hogy azt megnyomták-e.)* Ha a kontroller online, akkor az általa küldött 0 és 255 közé eső, a kívánt sebességet reprezentáló adatot áttranszformálja egy -255 és 255 közé eső értékre. A transzformáció eredményeként az eredetileg 0 és 127 közötti értékek -255 és 0 közé fognak esni; míg az eredetileg 127 és 255 közötti értékek 0 és +255 közé kerülnek. **A negatív tartomány a hátramenetet, a pozitív az előrehaladást, a kapott adat abszolútértéke pedig a sebességet reprezentálja.**

Az autó ugyanakkor nem indul meg ha a sebesség mértéke nem halad meg egy bizonyos szintet. Ezt a szintet a `MIN_SEBESSEG` állandó tárolja, aminek az értéke jelen projektben 100. Az alsó limit bevezetésének két oka van. Egyrészt a PWM-mel vezérelt DC motor bizonyos szint alatt értékelhetetlenül lassan vagy egyáltalán nem mozog, másrészt így a távirányítót tartó kéz akaratlan finom mozgásai nem indítják be a motort.

Mielőtt a függvény visszatérne a sebesség értékével beállítja az irányt a H híd In 1 illetve In 2 lábainak be- illetve kikapcsolásával, majd ellenőrzi, hogy a lokátortól lekért adatok alapján a kívánt irányban van-e akadály a megadott távolságon belül. Ezt a távolságot az `AKADALY` állandó tárolja. Ha van akadály, akkor a sebesség értékét nullázza.

    int sebessegSzamitasa() {
        if (kontrollerGomb == 1 && kontrollerOnline) {
            int sebesseg = map(kontrollerSebesseg, 0, 255, -255, 255);
            if (sebesseg < -MIN_SEBESSEG) {
                digitalWrite(MOTOR_ELORE, LOW);
                digitalWrite(MOTOR_HATRA, HIGH);
                if (hatsoLokator < AKADALY) sebesseg = 0;
                else sebesseg = -sebesseg;
            }
            else if (sebesseg > MIN_SEBESSEG) {
                digitalWrite(MOTOR_ELORE, HIGH);
                digitalWrite(MOTOR_HATRA, LOW);
                if (elsoLokator < AKADALY) sebesseg = 0;
            }
            else sebesseg = 0;
            return sebesseg;
        }
        else return 0;
    }

### Az I2C működése a központi alegységben

A központi alegység *master* módban vesz részt a I2C buszon zajló kommunikációban. A lokátorhoz hasonlóan ezen is a program `setup()` részében kell inicializálni ezt a funkiciót a `Wire.begin();` hívással, ám itt nem szükséges címet adni az egységnek és nincsenek eseménykezelő rutinok sem.

A lokátor adatainak lekérésre a `lokatorOlvasása()` hívásával történik. Ennek első lépése az adatkérési szándék jelzése a lokátor számára a `Wire.requestFrom()` hívással, amelyben az eszköz címe mellett azt is jelezni kell, hogy hány bájt adatot kíván fogadni. A fogadás végül akkor történik meg, ha a slave eszköz küldi az adatokat. A - jelen prototípus esetében - kétszer 1 bájt adatot a `Wire.read()` függvénnyel olvassa be a két szenzor adatainak tárolására szolgáló változóba.

    void lokatorOlvasasa() {
        Wire.requestFrom(0x02, 2);
        if (Wire.available()) {
            elsoLokator = Wire.read();
            hatsoLokator = Wire.read();
        }
    }

### Áramellátás

A prototípus két alegysége közös feszültségforrásról működik: 4 db AA ceruzaelem látja el az áramköröket. Az elemek egy kapcsolóval ellátott dobozban vannak, amely a panelre forrasztott lábakhoz csatlakozik. A DC motort ettől függetlenül egy 9 voltos elem működteti amelynek pozitív oldalát a H híd 8. lábára, a negatív oldalát az központi alegység földeléséhez kell csatlakoztatni.

## A két alegység összekapcsolása

Azért, hogy a mozgás közben keletkező rezgések, rázkódás ne szakítsa meg az áramköröket a két alegység áramköreinek alkotóelemeit egy közös panelre forrasztottam. A panelre került a motorokat vezérlő központi alegység teljes áramköre és a lokátor alegység szenzorainak csatlakozófelülete is. A panel alján lábakat alakítottam ki, hogy azt vezetékek használata nélkül közvetlenül lehessen csatlakoztatni az Arduino UNO paneljéhez. Így alkot közös egységet a kocsi két része.

![KicsiKocsi - a központi egység két alegységének összeillesztése](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/alegys%C3%A9gek%20%C3%B6sszeilleszt%C3%A9se.jpg)

Összeillesztés után a két alegység földelése is közös lesz. Az Arduino UNO panelek kialakítása miatt az I2C kommunikációhoz szükséges SCL és SDA csatlakozók a túloldali pinekhez képest nem szabványos helyen vannak, így azokat külön vezetékkel kell összekapcsolni. Az összekapcsolással létrejött központi egység paneljének csatlakozói:

![A központi egység paneljének catlakozói](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/k%C3%B6zpont_csatlakozok.jpg)

1. "SCL" csatlakozó (ezt kell összekötni a 19. csatlakozóval a panelen)
2. "SDA" csatlakozó (ezt kell összekötni a 18. csatlakozóval a panelen)
3. A hátsó ultrahangos távolságmérő "Trigger" csatlakozója
4. A hátsó ultrahangos távolságmérő "Echo" csatlakozója
5. A hátsó ultrahangos távolságmérő "Gnd" csatlakozója
6. A hátsó ultrahangos távolságmérő "Vcc" csatlakozója
7. Az első ultrahangos távolságmérő "Trigger" csatlakozója
8. Az első  ultrahangos távolságmérő "Echo" csatlakozója
9. Az első  ultrahangos távolságmérő "Gnd" csatlakozója
10. Az első  ultrahangos távolságmérő "Vcc" csatlakozója
11. A szervo motor "Vcc" csatlakozója
12. A szervo motor "Signal" csatlakozója
13. A szervo motor "Gnd" csatlakozója
14. A DC motor feszültségforrásának '-' oldala
15. A DC motor feszültségforrásának '+' oldala
16. A DC motor 2. bemenete (hátramenet)
17. A DC motor 1. bemenete (előremenet)
18. "SDA" csatlakozó (ezt kell összekötni a 2. csatlakozóval)
19. "SCL" csatlakozó (ezt kell összekötni a 1. csatlakozóval)
20. A panel feszültségforrásának '+' oldala (felső csatlakozó)
21. A panel feszültségforrásának '-' oldala (alsó csatlakozó)

## További fejlesztési lehetőségek

A kocsi programja egyrészt fel van készítve a távirányító nyomógombbal történő bővítésére. Ha ez megtörténik, akkor tulajdonképpen változtatás nélkül alkalmas az újítás fogadására. Elképzelhető további fejlesztés annak érdekében, hogy ne csak a központi egység tudjon jelezni, abban az esetben, ha megszakadt a kapcsolata a távirányítóval, hanem legyen visszafelé irányuló adatküldés is, így a távirányítón található LED is jelezheti, hogy online van-e.

A központi egység WiFi modullal történő kiegészítése esetén az adatokat küldhetne egy internetes adatbázisba a működési paramétereivel. Erre a lokátor modul fejlesztése jelenthet megoldást.

# Az alváz

Az alváz felépítéséhez, játékboltokban kapható egyszerű fém építőjáték elemeit használtam fel.

![KicsiKocsi - fém építőjáték az alvázhoz](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/f%C3%A9m%C3%A9p%C3%ADt%C5%91.jpg)

A kocsi a kormányművén két helyen van olyan illesztés, amelyeknek el kell fordulniuk egymáshoz képest. Az elfordulás miatt e két helyen a csavaranyák kilazulhatnak, ezért ezt a két a csavart önzáró anyával szereltem.

# A fejlesztés során felmerült problémák

### Accelerometer vs. Gyroscope probléma

Számomra rejtélyes okból kifolyólag a giroszkóp és a gyorsulás adatait tároló változók nevei felcserélődtek vagy az MPU6050 modulban vagy a hozzá tartozó implementációkban. Kísérletezés közben azt tapasztaltam, hogy a „gyroscope” és az erre utaló elnevezésű változók valójában a gyorsulási adatokat adják vissza, miközben az „accelerometer”-re utaló elnevezésű változókból lehet kinyerni az aktuális szögelfordulás mértékét.

### Giroszkóp vs. emberi csukló probléma

A KicsiKocsi a kormányzás irányát és a haladás sebességét a távirányító giroszkópjának állapota alapján határozza meg. A giroszkóp állapotát pedig a felhasználó kéztartása. Azt figyeltem meg, hogy minél inkább megközelíti a 90 fokot egy adott tengelyen az elfordulás mértéke, annál nehezebb a rá merőleges tengelyen 0 foktól jelentősen különböző mértékű elfordulást produkálni. A gyakorlatban ezt azt jeleni, hogy minél inkább fordítom a kormányt annál kevésbé pörög a motor és fordítva: minél nagyobb sebességgel haladok, annál kevésbé lehet elfordítani a kormányt.

A jelenség okát az emberi csukló adottságaiban kell keresni. Igen nehéz *természetes kézmozdulatokkal* egyszerre két tengelyen 90 fokos elfordulást produkálni. A két tengely "közé" 45 fokban bedöntött giroszkóp pedig értelem szerűen nem mutathat száz százalékos kitérést. A jelenség kiküszöbölésére felmerült a harmadik iránykomponens bevonása, azonban a méréseim szerint annak változása nem korrelál az első két tengely adataival.

Jó megoldás lehet, hogy a távirányító által közvetített "kanyarodás" érték egészüljön ki egy sebesség komponenssel. A sebesség irányának meghatározásához bizonyos mértékben előre vagy hátra kell dönteni a kontrollert de a sebesség főként az oldalra billentés mértékéből származna. (Hátránya, hogy így nem lehet lassan kanyarodni.)

Megoldás lehet az is, hogy az eszköz ne 90 fokos megdöntés/billentés esetén hanem már 45 foknál érje el a teljes sebességet illetve a kanyarodás maximális szögét, így a felhasználó nem akarja teljesen elfordítani a csuklóját. (Hártány, hogy így felére csökken a vezérlés "felbontása".)

### PWM vs. tone() probléma

Miért csak addig működik a szervo motor, amíg először be nem kapcsol a csipogó? Már e két - látszólag össze nem függő - dolog közötti kapcsolat felfedezése is sokáig eltartott és aztán még jócskán kutatni kellett, mire megtaláltam a megoldást: a `tone()` használata fennakadásokat okoz a PWM működésében a digitális 3-as és 11-es pineken. A fejlesztésnek ebben a fázisában az Arduino történetesen éppen a 3-ason küldte (volna) a vezérlőjelet a szervonak. A kézenfekvő megoldás az volt, hogy a szervo és a DV motor vezérlőit nem erre a két lábra csatlakoztattam.

### A Wifi-s Arduino problémája

Számomra máig nem teljesen világos okból a központi egység nyákjára forrasztott modulok nem működöttek, ha összeillesztettem az Arduino WiFi R2-es modullal. Ha szátválasztottam őket ismét minden működött. Ha a panelt egy Arduino UNO-val illesztettem össze szintén minden működött. Hovatovább a WiFi-s Arduino és a nyák a breadboardon összekapcsolva is működőképes volt. Nem véletlen, hogy a mellékelt képeken az utolsó fázis kivételével végig a WiFi-s Arduino látható a lokátor egységben. Végül kénytelen voltam lecserélni a a WiFi-s Arduino-t UNO-ra, amivel sajnos le kellett mondanom a KicsiKocsi internetes csatlakozásáról és minden előnyről ami ezzel járt volna.