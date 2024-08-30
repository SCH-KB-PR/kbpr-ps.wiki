# KBPR script 2.0 részletes használati útmutató

<!-- idk ez ilyen... belelóg a vonal -->
<img src="https://github.com/Gilgames32/kbpr-ps/assets/91968230/98559228-8d2e-46fe-8d28-6beb6751f587" width="512" align="right">

## Fájl

> [!IMPORTANT]
> A kiterjesztés, még mindig `.png` vagy `.jpg`! `.pdf` *még* nem lehetséges.

### Több fájl
Több fájl mód esetén a mennyiségből szorzó lesz, és a tallózás mappát fog kérni. A mappa minden elemét azonos méretűre fogja nyújtani.
> [!WARNING]  
> A mappában található **összes** fájl felhasználásra fog kerülni!

Csak azokat a képeket tedd a mappába, amik tényleg kellenek.

### Fájl/mappa, tallózás
Több fájltól függő, de szerintem magától értetődő.

### Hibajelzés
Nyit egy [új issue](https://github.com/SCH-KB-PR/kbpr-ps/issues/new/choose)-t.

### Súgó
[Rekúrzió.](https://github.com/SCH-KB-PR/kbpr-ps/wiki/Photoshop-script-dummy-guide)

## Papír

### Papírhenger
Nyomtatóban lévő papír szélessége milliméterben. Rá van ragasztva a nyomtatóra, csak le kell olvasni.

### Margó
A dokumentum $2 * margó$ -val keskenyebb lesz.
> [!NOTE]  
> Az esetek többségében hagyhatod 5 mm-en. A nagyplakát margó nélküli, de ezt be is állítja magának.

#### Példa:
<img src="https://github.com/SCH-KB-PR/kbpr-ps/assets/28264530/9f020849-0eb7-4788-9e62-f8e12ef2f1c2" width="512" align="right">

- [Rendes formátum](https://github.com/SCH-KB-PR/kbpr-ps/assets/28264530/9f020849-0eb7-4788-9e62-f8e12ef2f1c2)
- 10 db A6-os szórólap 
- 10 mm-es **margó** 
- 2 mm-es **köz** 


### Papírméret
Előbeállítások:
- **A0-A7**: [szabványos méretek](https://www.papersizes.org/a-sizes-in-pixels.htm)
- **Nagyplakát**: itt sok dolgunk nincs, 1600 mm x 914 mm, 1,75:1-es képarány
- **Körmatrica**: 
    - 70 mm átmérőjű vágóforma + 2 mm ráhagyás, beállítja magának a körmaszkot
> [!TIP]
> A legjobb eredményhez érdemes a [matrica sablont](https://github.com/SCH-KB-PR/kbpr-ps/tree/main/psd_templates/sticker) használni.

- **Kitűző**: 70 mm széles forma, középső 58 mm hasznos, 53 mm látható elölről
> [!WARNING]  
> Kitűzőhöz mindenképpen használd a [kitűző sablont](https://github.com/SCH-KB-PR/kbpr-ps/tree/main/psd_templates/badge), különben a szélei nem fognak látszódni!

- **Egyéb**:
    - itt szabadon garázdálkodhatunk, a kiválasztott fájl (mappa esetén az első fájl) képarányaihoz igazodik
    - feloldja az egyéni méret panelt
        - a pipa állítja, hogy rögzítve legyen-e a képarány
        - a két szövegdobozban állítható a szélesség (W) és magasság (H) milliméterben
    - igény szerint a körmaszk is megengedett

### Felbontás
A dokumentum felbontása.
- 300 ppi: alapértelmezés
- 600 ppi: matricákhoz és kitűzőkhöz
> [!NOTE]  
> Az esetek többségében hagyhatod 300 ppi-n. A matricákhoz és a kitűzőkhöz 600-at érdemes, de ezt be is állítja.

> [!IMPORTANT]
> A script **nem konvertál** ppi-k között. Ajánlott a `plakát >= 300 ppi`, mert nem lesz elég a pixel szám. [Bővebb olvasmány](https://www.adobe.com/uk/creativecloud/photography/discover/dots-per-inch-dpi-resolution.html) a dologról.

## Mennyiség

### Mennyiség/szorzó
Itt adjuk meg hányszor szerepeljen egy-egy fájl.

### Korrigálás
A script megpróbál a legkevesebb felesleggel dolgozni, a képek táblázatszerűen szerepelnek majd a dokumentumon. Előfordul viszont, hogy a táblázat utolsó sora (amennyiben a darabszám nem osztható az oszlopszámmal) nem lesz teljesen kitöltve. Ha bepipálod a korrigálást, akkor az üres cellákba is fog kép kerülni. A kapcsoló mellett látod, hogy így hány darab lesz a végeredmény. 

## Elrendezés

### Köz
Cellák között hagyott hely milliméterben. A szélekre nem tesz.

### Segédvonalak
Vágást segítő fekete vonalak.
> [!IMPORTANT]  
> A script nem tudja állítani az ecsetméretet! A klubszobai gépen *elvileg* be van állítva, hogy **a ceruza 1px** vastag legyen. Ha vastagabb vonalakat kapsz, nézd meg, hogy tényleg így van-e.

### Körmaszk
Elsősorban körmatricákhoz, de egyébbel is működik. Kör alakúra vágja a matricákat. A maszkot a kép méretéhez igazítja, és ugyan úgy nyújtja, tehát valójában ellipszismaszk.

*(A `misc/circleStickerMask.png`-t tölti be, ha nagyon akarod, ki lehet cserélni a maszkot másra, de a működése nem garantált.)*

### Infópult
Mielőtt leokézod, ide kiszámol néhány részletet. Egyszer azért érdemes átfutni. 
A maximum megengedett magasság 10 méter. (A Photoshop valószínűleg előbb fogja amúgy is feladni, minthogy egy ilyet generálj :P)
