# Velyndra 3D Studio 1.0 · Windows 10 és 11 x64

**A korábbi, EXE-telepítős kiadást Defender-riasztás miatt visszavontuk.** A régi példányt ne indítsd el és ne küldd tovább. A jelzett elemet hagyd karanténban. Ha az új kiadásnál riasztást kapsz, állj meg, és jelezd a tulajdonosnak. [Microsoft – Védelmi előzmények](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app)

## Letöltés és ellenőrzés

1. Nyisd meg az aktuális [Velyndra-3D-1.0-Private.zip](./Velyndra-3D-1.0-Private.zip) fájlt a **main** ágon, és kattints a **Download raw file** gombra. A privát tárolóhoz meghívás kell. A ZIP-nek nincs jelszava. Ha a **Code → Download ZIP** gombot használtad, először a külső GitHub-archívumot bontsd ki.
2. A belső ZIP mappájában PowerShellből a `Get-FileHash -Algorithm SHA256 .\Velyndra-3D-1.0-Private.zip` paranccsal ellenőrizd a letöltést. Csak ha a kapott érték egyezik az alábbival, akkor folytasd.
3. A Windows Intézőben válaszd **Az összes kibontása** lehetőséget. Új, üres, rövid elérési útvonalú mappát használj. A korábbi telepítésre ne másold rá. A ZIP-ben nincs EXE vagy DLL. A fehér ikonos segédfájlokat hagyd a helyükön.

**A belső ZIP SHA-256 értéke**

`f78f563c6f3fcd2b8116d15df4935587f79b775d29b62b4e09e330841922368f`

## Indítás

1. A kibontott **Velyndra-3D** mappában futtasd egyszer az **install.bat** fájlt. Az ablakot hagyd nyitva. Az első telepítés internetkapcsolatot és legalább 10 GB szabad tárhelyet igényel. A program letölti az uv csomagkezelőt, a Python-környezetet, a csomagokat és a modelleket. A telepítő ellenőrzi az uv és a modellek SHA-256 értékét.
2. A **start.bat** indítja a Studiót. Az első indításkor mentsd el az egyedi, 32 karakteres Free kulcsodat, majd hozz létre helyi fiókot. A licencállapot ellenőrzéséhez internet kell. A kulcsot és a jelszót tartsd titokban.
3. A **stop.bat** állítja le a helyi kiszolgálót. A kibontott mappában részletes magyar útmutatót találsz. [Discord-támogatás](https://discord.gg/EFBESg53Qg)

Privát tesztkiadás. A csomagodtól függően a Venus 1.0, 1.1, 1.2, 1.2 Pro és 1.2 Lab használható. A képfeldolgozás helyben fut. A fotón takart részek becslések. Nyomtatás előtt ellenőrizd a méretet és a hálót. A külső összetevők licencei a ZIP-ben találhatók.
