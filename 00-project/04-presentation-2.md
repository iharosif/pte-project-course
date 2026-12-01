---
<!--@slide Fő slide -->

<!-- @set-align left -->
<!-- 5xl -->
# Kliensoldali előrejelzés és szerverrel történő állapot-egyeztetés többszereplős játékban
Szerző: Ihárosi Ferenc

Neptun: AXFISX

Témavezető: Novák Péter

Projektazonosító: 2026-NP-01

---
<!--@slide Összefoglalás-->

<!-- @set-align left -->
## A specifikáció összefoglalása
A hálózati körülmények hatásának vizsgálata az online játékélményre
<!--@gap 4-->
- Feladat:
    -  Kliensoldali előrejelzés elkészítése
	-  Szerverrel történő állapotegyeztetés elkészítése
	-  Hálózati körülmények szimulálása

---
<!--@slide Felhasználási utak-->

<!-- @set-align left -->
## Fő felhasználói utak és követelmények
- Szerver: 
    - Terminálon keresztül
	- például: ./server -p 9999
- Demonstrátor:
    - Szerverhez csatlakozási út
	- Játékfelület
- Proxy:
    - Parancssoros alkalmazás
	- A felhasználó beírja, hogy milyen paraméterek szerint akarja futtatni a szimulációt (pl. set delay 50)
	- Futtatás után, statisztika kiírása

---
<!--@slide Kezdeti javaslat-->

<!-- @set-align left -->
## Kezdeti technikai javaslat
- Szerver:
    - C++/Boost
	- Tárolja a mérvadó játékállapotot
	- Klienstől fogadja a bementeket, lejátsza őket
- Kliens (demonstrátor):
    - C++/SFML/Boost
	- 3 szálú architektúra (kommunikációs, frissítős, renderelős)
	- Interpoláció, bufferelés
- Proxy:
    - Python/pydivert
	- Kliens és a szerver közötti adatforgalom irányítása
	- Többféle irányítási stratégia (késleltetés, eldobás, keverés)

---
<!--@slide Megvalósítási terv-->

<!-- @set-align left -->
## A 2. félév megvalósítási terve
Összesen 3 fázis
1. Szerver elkészítése (1-5 hét)
2. Demonstrátor elkészítése (6-11)
3. Proxy elkészítése (12-14)

---
<!--@slide Folytatás-->

<!-- @set-align left -->
## Nyitott kockázatok és következő lépések
Kockázatok:

- C++ szeszélyei
<!--@gap 5-->
Következő lépések: 

- Terv véglegesítése
- Megvalósítás elkezdése