# Manuál — Pomocník pre seniorov (`alzheimer.sanoai.sk`)

Jednoduchá a bezúdržbová webová aplikácia (PWA) navrhnutá pre seniorov a ľudí s poruchami pamäte (Alzheimerova choroba) a ich rodinu / opatrovníkov.

---

## 1. Časť pre seniora (hlavná obrazovka)

Po otvorení aplikácie vidí senior iba veľké, pokojné a dobre čitateľné prvky:

1. **Čas a orientácia v dni**
   - Zobrazuje aktuálny čas, časť dňa (*Ráno, Dopoludnie, Obed, Popoludnie, Večer, Noc*), presný dátum a **najbližšiu nesplnenú úlohu alebo liek**.
2. **📌 Odkaz na dnes + 🔊 Vypočuť**
   - Krátka správa od rodiny (napr. kedy kto príde na návštevu).
   - Po ťuknutí kdekoľvek na žltú kartu aplikácia odkaz **prečíta nahlas po slovensky**.
3. **🏠 ÍSŤ DOMOV**
   - Jedným ťuknutím spustí pešiu navigáciu domov (na iPhone otvorí Apple Mapy, na Androide Google Mapy) na adresu, ktorú nastavila rodina.
4. **🆘 ZAVOLAŤ POMOC**
   - Po stlačení sa spustí **5-sekundové odpočítavanie** s hlasovým upozornením a veľkým tlačidlom **„✖️ ZRUŠIŤ (Omyl)“**, aby nedošlo k nechcenému vytočeniu pri trase rúk.
   - Po 5 sekundách (alebo po stlačení *„Volať ihneď“*) uloží GPS polohu a vytočí číslo opatrovníka.
5. **📋 Dnešný plán a lieky**
   - Ťuknutím na riadok si senior úlohu/liek označí ako splnenú (`✅`), tlačidlo **🔊** ju prečíta nahlas.
   - **Každý nový deň sa splnené úlohy automaticky resetujú** na nesplnené (`⭕`), takže ranné lieky sú vždy pripravené nanovo.
6. **❤️ Moja rodina a blízki**
   - Karty s fotkou, menom a vzťahom (napr. *Zuzka – Vaša dcéra*).
   - **🔊 Kto je?** — aplikácia nahlas povie meno a vzťah.
   - **📞 Volať** — okamžite vytočí daného člena rodiny.

---

## 2. Časť pre rodinu / opatrovníka („⚙️ Pre rodinu“)

1. Vpravo hore ťuknite na **„⚙️ Pre rodinu“**.
2. Zadajte PIN opatrovníka (predvolený pri prvom spustení je **`1234`**, odporúčame zmeniť v nastaveniach).
3. V správe môžete nastaviť:
   - **Dnešný odkaz pre pacienta**
   - **Adresu domova** (pre tlačidlo *ÍSŤ DOMOV*)
   - **Telefónne číslo opatrovníka** (pre tlačidlo *ZAVOLAŤ POMOC*)
   - **Nový PIN opatrovníka** (min. 4 znaky)
   - **Úlohy a lieky** (čas + názov)
   - **Členov rodiny** (meno, vzťah, telefón, voliteľný `https://` odkaz na fotku)
4. Nezabudnite kliknúť na **„💾 Uložiť nastavenia“**.

---

## 3. Prenos nastavení na mobil seniora (QR kód alebo odkaz)

Aplikácia nepotrebuje žiadny účet, registráciu ani serverovú databázu:
1. Keď opatrovník všetko nastaví vo svojom mobile, v sekcii **„🔗 Prenos na telefón pacienta“** sa automaticky vygeneruje **QR kód** aj **odkaz**, ktoré obsahujú všetky nastavenia.
2. **Na mobile seniora** stačí:
   - buď oskenovať QR kód fotoaparátom,
   - alebo kliknúť na **„📋 Skopírovať odkaz pre pacienta“** a poslať ho cez WhatsApp / SMS.
3. Po otvorení odkazu sa všetky lieky, kontakty, adresa aj odkaz uložia priamo do telefónu seniora.

*(Poznámka: Keďže dáta sú uložené priamo v telefóne, pri každej väčšej zmene plánu stačí poslať nový odkaz / znova naskenovať QR kód. Ak senior stlačí SOS na svojom mobile, záznam o poslednej GPS polohe sa uloží v jeho telefóne.)*

---

## 4. Pridanie na plochu mobilu a Widget (prístup jedným ťuknutím)

### iPhone (Safari)
1. Otvorte `https://alzheimer.sanoai.sk/` (alebo prijatý odkaz od rodiny) v **Safari**.
2. Ťuknite na ikonu **Zdieľať** (štvorček so šípkou hore).
3. Vyberte **Pridať na plochu** → **Pridať**. Na ploche sa vytvorí veľká ikona **Pomocník**, ktorá sa otvára na celú obrazovku bez lišty prehliadača.
4. *(Voliteľne – veľký iOS Widget):* V aplikácii **Skratky (Shortcuts)** vytvorte skratku *„Otvoriť URL: https://alzheimer.sanoai.sk/“* (prípadne druhú pre priame volanie opatrovníka) a pridajte si na plochu **widget Skratiek**.

### Android (Chrome)
1. Otvorte `https://alzheimer.sanoai.sk/` v prehliadači **Chrome**.
2. V menu **⋮** vyberte **Pridať na plochu** / **Inštalovať aplikáciu** (alebo v režime *Pre rodinu* kliknite na tlačidlo **„📲 Pridať ikonu na plochu teraz“**).
