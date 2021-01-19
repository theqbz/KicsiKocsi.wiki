**A „kicsikocsi” egy kézmozdulatokkal vezérelhető, vezeték nélküli távirányítós jármű prototípusa. A prototípus egy projektmunka eredménye, amelyet a Széchenyi István Egyetem Mikroelektromechanikai rendszerek elnevezésű tárgy teljesítéséhez kellett megvalósítani a 2020/21-es tanév, őszi félévében.**

A prototípus két különálló részből áll: a jármű és a kézbe vehető távirányító. A távirányítóban lévő giroszkóp érzékeli, hogy az eszközt milyen irányba döntötték meg - ennek segítségével mozgatható a kocsi. Előre döntve előre, hátra döntve hátra indul el, a kormánymozdulatokat a jobbra illetve balra döntés mértéke határozza meg.

A központ ultrahangos érzékelői folyamatosan ellenőrzik, hogy a kocsi előtt és mögött milyen távolságra van akadály. Ahhoz, hogy a kocsi álló helyzetből elinduljon, a legközelebbi akadálytól 20 centiméternél nagyobb távolságnál kell lennie. Menet közben a motor leáll, ha 20 centiméteres távolságon belülre kerül egy akadály. _(A távolsági adatok átlagolása miatt a kocsi 20 centiméternél közelebb is kerülhet egy akadályhoz mielőtt a motor megáll.)_

Az autó a rajta található csipogó (piezzo hangkeltő) segítségével küld értesítést arról, hogy élő-e a kapcsolata a távirányítóval. Ha a központ elveszíti a kapcsolatot a távirányítóval, akkor kb. 8 másodpercenként jelzést ad le egészen addig, amíg a távirányító újra online állapotba kerül. Utóbbit ennek megtörténtekor egyetlen hangjelzéssel nyugtázza. 

### Áramellátás, csatlakozók

A távirányító működtetéséhez 6-12 V-os feszültségforrás használható – például 4 darab AA típusú ceruzaelem. Hasonló módon táplálható az autó (központi egység) áramköre. A motor meghajtásához ebben a prototípusban egy harmadik feszültségforrás szükséges. A feszültségforrások csatlakoztatásához mindkét panelen megtalálhatók a szükséges csatlakozók.

![Áramellását biztosító csatlakozók a kicsikocsi paneljein](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/feszultsegforrasok.jpg)

A központi egység paneljének csatlakozói - lásd az alábbi ábrát:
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

![A központi egység paneljének catlakozói](https://github.com/theqbz/kicsikocsi/blob/master/rajzok/k%C3%B6zpont_csatlakozok.jpg)

### Méretek

**Autó**

Hosszúság: 24 cm<br />
Szélesség: 12 cm<br />
Magasság: kb. 15 cm<br />
Súly:

**Távirányító**

Hosszúság: 7 cm<br />
Szélesség: 7 cm<br />
Magasság: 4 cm<br />
Súly:

