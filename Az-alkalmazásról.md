Az alkalmazás gépelt jegyzetek tárolására, megosztására, törlésére használható webes felület.


## Felhasznált eszközök

* flask
* (Flask-SQLAlchemy)
* (flask-login)
* python
* javascript
* HTML,CSS

## Funkciók

* Regisztráció/bejelentkezés
* Jegyzet felvétel
* Jegyzet törlése
* Jegyzet megosztása a regisztrált felhasználókkal

## Működése

Az alkalmazás alapját egy navigációs sáv képezi, ez mindig megjelenik. Ennek segítségével lehet navigálni a bejelentkezés, regisztráció és home oldalak között. A home oldalt csak bejelentkezés után érjük el. Ez az oldal a jegyzetek kezelésére szolgáló oldal.

A jegyzeteket SQL adatbázisban tároljuk, ami automatikusan létrejön, ha először futtatjuk az alkalmazást. Két táblából áll, egyikben a felhasználók, másikban a jegyzetek vannak etlárolva. Felépítését részletesen bemutatom a vizsgán. (falsk-SQLAlchemy)

Regisztrációkor ellenőrzi a megadott adatok helyességét a rendszer és csak úgy enged regisztrálni, majd hashelve tárolja a jelszót. Az alkalmazás flask-logint használ.

Belépve a home oldalon felvehetjük jegyzeteinket, ilyenkor új sor kerül az adattáblába, amely felhasználóhoz kapcsolja a jegyzetet. A jegyzetet megoszthatjuk a többi felhasználóval, akik a legördülő listán megjelennek. A jegyzeteket törölni is lehet.

A keretrendszer a flask nevű könyvtár.





