---
title: "03-presentation-1"
---

<!--@slide Cím-->
<!-- @layout AB/AC -->

<!-- 5xl -->
# Kliensoldali előrejelzés és szerverrel történő állapot-egyeztetés többszereplős játékban
<!--@gap 4-->
<!-- @set-align left -->
<!--@set-scale 130%-->

**Szerző:** Ihárosi Ferenc

**Neptun:** AXFISX

**Témavezető:** Novák Péter

**Projektazonosító:** 2026-NP-01

---
<!-- @slide A probléma -->

<!-- @set-align left -->
<!-- 5xl -->
## Mi a probléma?
<!--@gap 4-->
* Az online játékokban a játékélményt nagyban befolyásolják a hálózati körülmények
* Megoldás:
	* Kliens-oldali előrejelzés
	* Szerverrel történő állapot-egyeztetés és szinkronizálás

---
<!-- @slide Célfelhasználók -->

<!-- @set-align left -->
<!-- 5xl -->
## Célfelhasználók
<!--@gap 4-->
* Játékfejlesztők
* Játékosok
* Általános érdeklődők

---
<!--@slide Tervezett hatókör-->

<!-- @set-align left -->
<!-- 5xl -->
## Tervezett hatókör
<!--@gap 4-->
* demonstrátor (egyszerű videojáték)
* szerver elkészítése
* egyszerű protokoll elkészítése az állapot-egyeztetés
* kétféle szinkronizációs technika (interpoláció és valami egyszerű)
* hálózati körülmények szimulálása
* mérések/összehasonlítások elvégzése

---
<!--@slide Főbb folyamatok-->

<!-- 5xl -->
## Főbb folyamatok
<!--@gap 4-->
<!-- @set-align center -->
<!--@set-scale 80%-->
```mermaid 
flowchart LR
A[Szerver] --> B[Proxy]
B --> C[Demonstrátor]
B --> A
C --> B
```
<!--@gap 10-->
```mermaid 
flowchart LR
A(Logok) --> B[Adatfeldolgozó]
B --> C[Vizualizáció]
```

---
<!--@slide Kezdeti felhasználói utak-->

<!-- @set-align left -->
<!-- 5xl -->
## Kezdeti felhasználói utak
<!--@gap 4-->
* Demonstrátor:
	* Belépési felület
	* Játékfelület
* Szerver:
	* Nincsen semmilyen felhasználói felület, csak el kell indítani
* Proxy:
	* cli-os alkalmazás
	* környezeti változók alapján irányítja a forgalmat

---
<!--@slide Következő lépések-->

<!-- @set-align left -->
<!-- 5xl -->
## Következő lépések
<!--@gap 4-->
1. Implementációs terv véglegesítése
2. Javaslattétel
3. Megvalósítás