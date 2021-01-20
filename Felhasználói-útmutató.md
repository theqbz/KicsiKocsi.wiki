**A „kicsikocsi” egy kézmozdulatokkal vezérelhető, vezeték nélküli távirányítós jármű prototípusa. A prototípus egy projektmunka eredménye, amelyet a Széchenyi István Egyetem Mikroelektromechanikai rendszerek elnevezésű tárgy teljesítéséhez kellett megvalósítani a 2020/21-es tanév, őszi félévében.**

A prototípus két különálló részből áll: a jármű és a kézbe vehető távirányító. A távirányítóban lévő giroszkóp érzékeli, hogy az eszközt milyen irányba döntötték meg - ennek segítségével mozgatható a kocsi. Előre döntve előre, hátra döntve hátra indul el, a kormánymozdulatokat a jobbra illetve balra döntés mértéke határozza meg.

A központ ultrahangos érzékelői folyamatosan ellenőrzik, hogy a kocsi előtt és mögött milyen távolságra van akadály. Ahhoz, hogy a kocsi álló helyzetből elinduljon, a legközelebbi akadálytól 20 centiméternél nagyobb távolságnál kell lennie. Menet közben a motor leáll, ha 20 centiméteres távolságon belülre kerül egy akadály. _(A távolsági adatok átlagolása miatt a kocsi 20 centiméternél közelebb is kerülhet egy akadályhoz mielőtt a motor megáll.)_

Az autó a rajta található csipogó (piezzo hangkeltő) segítségével küld értesítést arról, hogy élő-e a kapcsolata a távirányítóval. Ha a központ elveszíti a kapcsolatot a távirányítóval, akkor kb. 8 másodpercenként jelzést ad le egészen addig, amíg a távirányító újra online állapotba kerül. Utóbbit ennek megtörténtekor egyetlen hangjelzéssel nyugtázza. 

### Áramellátás, csatlakozók

A távirányító működtetéséhez 6-12 V-os feszültségforrás használható – például 4 darab AA típusú ceruzaelem. Hasonló módon táplálható az autó (központi egység) áramköre. A motor meghajtásához ebben a prototípusban egy harmadik feszültségforrás szükséges. A feszültségforrások csatlakoztatásához mindkét panelen megtalálhatók a szükséges csatlakozók.

![Áramellását biztosító csatlakozók a kicsikocsi paneljein](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/feszultsegforrasok.jpg)

A központi egység paneljén található további csatlakozók ismertetése a projekt műszaki leírásában található, "[A két alegység összekapcsolása](https://github.com/theqbz/kicsikocsi/wiki/M%C5%B1szaki-le%C3%ADr%C3%A1s#a-k%C3%A9t-alegys%C3%A9g-%C3%B6sszekapcsol%C3%A1sa)" című alfejezetben.

### Méretek

**Autó**

Hosszúság: 24 cm<br />
Szélesség: 12 cm<br />
Magasság: kb. 15 cm

**Távirányító**

Hosszúság: 7 cm<br />
Szélesség: 7 cm<br />
Magasság: 4 cm

