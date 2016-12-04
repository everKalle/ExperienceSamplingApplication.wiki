# Android

**Android Studio**
* Tõmmata Android Studio uusim versioon
* Kloonida repositooriumist projekt oma arvutisse (näiteks SourceTreega)
* Avada Android Studio
* File -> New -> Import Project...
* Navigeerida projekti kausta juurde ning avada see ning valida ExperienceSamplingApp
* Vajutada "OK"
* Valida Gradle > ExperienceSamplingApp > Tasks > build > build 
* Kui buildimisel tuleb build failed, siis lisada projekti taseme build.gradle faili android sektsiooni `lintOptions { abortOnError false }`
* Oodata, kuni käsk täidetakse, ning seejärel liikuda kausta ...\ExperienceSamplingApplication\ExperienceSamplingApp\app\build\outputs\apk, kus leidub fail app-debug.apk. See fail tuleb kanda omale telefoni sisemällu, ning telefonis navigeerida antud faili juurde ja käivitada see.

**Ilma Android Studiota**
* Kõigepeal tuleks tõmmata Android SDK, juhul kui masinas ei ole. Selle saab [siit](https://developer.android.com/studio/index.html#downloads). Valida näiteks "android-sdk_rxx.x.x-windows.zip"
* Allatõmmatud .zip fail tuleks extractida, soovitavalt hästi ligipääsetavasse kausta.
* Seejärel tuleks lahtipakitud kaust lahti võtta ning avada "SDK Manager"
* SDK Managerist tuleks installida mõni sobiv Androidi versioon. Soovitavalt näiteks Android 6.0 (API 23), kuid sobivad kõik 15-st hilisemad API versioonid. Et installida tuleb tabelis teha vastav linnuke checkboxi, soovitud Androidi versiooni ette. NB! Et aega ja kõvasti kettaruumi kokku hoida, võib tabelis vastava Android versiooni juurest rippmenüü lahti teha ja valida installeerimiseks ainult "SDK Platform". Seejärel tuleb vajutada "Install N packages". Allalaadimine ja installimine võib võtta omajagu aega.
* Lisaks tuleb veenduda, et arvutis on installeeritud Java Development Kit (JDK). Seda saab [siit](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html).
* Kui SDK Manager on vajalikud komponendid alla laadinud, siis tuleb meie Githubi repost kloonida meie projekti lähtekood ja panna see hästi kättesaadavasse kohta. Koodi on võimalik kloonida näiteks SourceTree-ga.
* Peale seda tuleks navigeerida ennast `...\ExperienceSamplingApplication\ExperienceSamplingApp\` kausta ning avada tekstiredaatoriga local.properties (local) nimeline fail ja asendada ära `sdk.dir=` väärtus sellega kausta asukohaga, kuhu eelnevalt lahti pakkisid või installeerisid allatõmmatud Android SDK. Näiteks: `sdk.dir=C\:\\MinuKaust\\android-sdk-windows` NB! kaustade eraldusformaat peab olema selline nagu failis juba olemasoleval seal.
* Peale seda tuleks käsureal liikuda jällegi `...\ExperienceSamplingApplication\ExperienceSamplingApp\` kausta, ning käivitada käsk `gradlew build` või `gradlew assemble`.
* Oodata, kuni käsk täidetakse, ning seejärel liikuda kausta `...\ExperienceSamplingApplication\ExperienceSamplingApp\app\build\outputs\apk`, kus leidub fail `app-debug.apk`. See fail tuleb kanda omale telefoni sisemällu, ning telefonis navigeerida antud faili juurde ja käivitada see.

# Back-end

**Lokaalselt**

* Installeerida [XAMPP](https://www.apachefriends.org/download.html) vaikimisi seadetega
* Käivitada XAMPP Control Panelis Apache ja MySQL moodulid
* Kloonitud projektist liigutada kaust `BackEnd` kausta `xampp\htdocs\`
* Avada brauseris `localhost/phpmyadmin`
* Luua uus andmebaas
* Valida loodud andmebaas ning liikuda seal alalehele SQL
* Käivitada SQL käsud [siit](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-endi-andmebaasi-loomise-SQL)
* Liikuda kausta `xampp\htdocs\BackEnd\application\config\`
* Muuta failis `config.php` rida:
 * `$config['base_url'] = 'https://experiencesampling.herokuapp.com/';`
 * reaks `$config['base_url'] = '';`
* Muuta failis `database.php` lõpus:
 * ![](http://i.imgur.com/X3y0UGd.png)
 * Vajadusel muuta ka username ja password väljad, kui andmebaasi kasutajnimi ja parool pole vaikimisi väärtustega
* Avada `localhost/backend`
* Logida sisse kontoga:
 * `Admin` / `admin123admin`