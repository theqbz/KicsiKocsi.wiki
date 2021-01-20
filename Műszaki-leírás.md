**A „kicsikocsi” projekt célja egy programozható mikrokontrollerre épített, kézmozdulatokkal vezérelhető, távirányítós autó létrehozása volt. A prototípus két fő egységből áll: a távirányító (kontroller) és a jármű (központi egység). Az áramkörök mindkét egységben Arduino fejlesztőplatformokra épülnek.**

# Távirányító

A kontrollerrel kapcsolatos célkitűzéseim: kézmozdulatokkal lehessen vezérelni, a mérete ne legyen (számottevően) nagyobb annál, mint ami a tenyeremben elfér és hogy vezeték nélkül csatlakozzon a központi egységhez. 

## Felépítése

- Arduino Nano
- MPU6050 (gyorsulásmérő és giroszkóp)
- nRF24L01 (2.4GHz adóvevő modul)
- LED + 220Ohm ellenállás
- Energiaforrás: 4×AA
- (nyomógomb + 10kOhm ellenállás)

Program: [taviranyito.ino](https://github.com/theqbz/kicsikocsi/blob/master/taviranyito.ino)

![https://github.com/theqbz/kicsikocsi/blob/master/rajzok/T%C3%A1vir%C3%A1ny%C3%ADt%C3%B3_schem.jpg](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/T%C3%A1vir%C3%A1ny%C3%ADt%C3%B3_schem.jpg)

### Giroszkóp: MPU6050

A mozdulatokat az MPU6050-ös gyorsulásmérő és giroszkóp modullal érzékeli a távirányító. A modul a szenzorok jeleit digitális értékekké alakítja át és az I2C protokoll segítségével kommunikál az Arduinova, ehhez SDA illetve SCL lábakat kölcsönösen csatlakoztatni szükséges. Az Arduino Nano esetében az SDA az A4-es, az SCL az A5-ös kimeneten található. A működtetéséhez szükséges az _MPU6050.h_ header fájl haszálata.

> **Valamilyen – számomra rejtélyes – okból kifolyólag a giroszkóp és a gyorsulásmérő adatok felcserélődtek**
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

Az így konszolidált értékeket a `map()` függvénnyel tömörítem a kívánt tartományba. A tömörítéssel egyrészt csökkenthető az értékek hirtelen ingadozása, másrészt az adatok így elférnek egy `byte` típusú változóban, amelyet a rádiós kapcsolattal továbbíthatunk.

    csomag[0] = map(cAx, XminNyers, XmaxNyers, minSeb, maxSeb);
    csomag[1] = map(cAy, YminNyers, YmaxNyers, minSzog, maxSzog);

### Rádió: nRF24L01

A kontroller vezetékek helyett rádiós kapcsolattal juttatja el a motort és a kormányt vezérlő adatokat a kocsinak. Erre a célra egy nRF24L01 típusú rádiós adóvevőt választottam. A 2,4 GHz-es sávot használó modulhoz nem szükséges külső antenna, mert azt a nyákra forrasztották. A modul az SPI interfészt használja az Arduino-val való kommunikációra. Használatához szükséges az SPI.h, RF24.h és az nRF24L01.h header fájlokra. 

*A modul 3,3 V fesztülségen működik*, ezért az Arduino 3,3 voltos kimenetére kell csatlakoztatni. A működtetéséhez összesen 5 kimenetet használ az Arduino-n, az SPI interfész 11-13 digitális pineket mindenképpen valamint emellett még két szabadon választott digitális lábat igényel.