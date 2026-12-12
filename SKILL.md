---
name: asset-license-audit
description: Audit asset licenses and fairness to creators before delivering or publishing a project (fonts, CC0 music/SFX, third-party material used with permission, external resources and GDPR). Use for "license audit", "can I use this commercially". / Audyt licencji assetów i uczciwości wobec twórców przed oddaniem lub publikacją (fonty, muzyka/SFX CC0, cudze materiały za zgodą, zasoby zewnętrzne i RODO). Używaj przy "audyt licencji", "czy mogę tego użyć komercyjnie".
---

# Asset license audit / Audyt licencji assetów

Reply in the user's language. / Odpowiadaj w języku użytkownika.

---

## English

Goal: the project is legal, safe, and fair to the people whose work it uses.

### 1. Inventory
For each asset: name, type, author, source (URL), where it is used. Input: asset list or project folder, plus intended use (client, web, print, social, resale, public repo).

### 2. Fonts
- Read the license text (OFL, Apache, commercial), not just the download page.
- Is web / app / print use and modification allowed? Is redistribution of the files allowed (e.g. in a public repo)?
- Fonts must be self-hosted, never loaded from a CDN.
- Search the code for: fonts.googleapis.com, fonts.gstatic.com, @import url(, <link ...fonts...>.
  PowerShell: `Get-ChildItem -Path . -Recurse -File | Select-String -Pattern "fonts.googleapis|fonts.gstatic"`

### 3. Music and SFX
- CC0: record the page URL, download date, and proof of the license.
- No proof = "not verified".
- Other CC licenses: check attribution (BY) and restrictions (NC, ND).

### 4. Third-party material used with permission
- Is there consent from the author (in writing; a message counts)? Scope: where, how long, in what form.
- Credits: author's name/handle + link (e.g. Instagram) in a visible place.
- Does the author know where and how the material is used?

### 5. External resources and GDPR
- Every request to a third-party server (fonts, scripts, embeds, maps) sends the visitor's IP address.
- Rule: self-host, or get user consent before loading.
- Reference: LG München I, 20 Jan 2022, 3 O 17493/20 (Google Fonts, IP address = personal data).
- Do not cite newer rulings or opinions without verifying the source.
- Poland: GDPR is called RODO there; the supervisory authority is UODO. For Polish projects write "RODO (GDPR)" in reports and check against RODO and Polish law (e.g. rules on cookies and similar technologies), not only the English-language GDPR text. Verify the current Polish provisions before citing article numbers.

### 6. Proposed fixes
After the report, propose concrete fixes. Never apply them without the user's confirmation.
- Remote font -> download from the official source, keep woff2, add a local @font-face with font-display: swap, remove the remote link/@import.
- Keep the license file (e.g. OFL.txt) next to the font files.
- Missing credits -> draft the credit line (name + link) and where to place it.
- Unverified CC0 -> list what proof to collect.

### Output
Table: Asset | Source | License/permission | Credits | External requests | Status (✅/⚠️/❌) | Action.
Then: what blocks delivery, what to fix first, proposed fixes.

### Rules
- Unknown source or missing permission = ❌.
- Never guess a license; write "not verified".
- Not legal advice. When in doubt, ask a lawyer.

---

## Polski

Cel: projekt jest legalny, bezpieczny i uczciwy wobec autorów, z których materiałów korzysta.

### 1. Inwentarz
Dla każdego assetu: nazwa, typ, autor, źródło (URL), gdzie użyty. Wejście: lista assetów albo folder projektu oraz planowane użycie (klient, web, druk, social, odsprzedaż, publiczne repo).

### 2. Fonty
- Czytaj tekst licencji (OFL, Apache, komercyjna), nie tylko stronę pobierania.
- Czy wolno użycie na stronie / w aplikacji / w druku i modyfikacje? Czy wolno rozpowszechniać same pliki (np. w publicznym repo)?
- Fonty hostowane lokalnie (self-hosting), nigdy z CDN.
- Szukaj w kodzie: fonts.googleapis.com, fonts.gstatic.com, @import url(, <link ...fonts...>.
  PowerShell: `Get-ChildItem -Path . -Recurse -File | Select-String -Pattern "fonts.googleapis|fonts.gstatic"`

### 3. Muzyka i SFX
- CC0: zapisz URL strony, datę pobrania i dowód licencji.
- Brak dowodu = "niezweryfikowane".
- Inne licencje CC: sprawdź wymóg atrybucji (BY) i ograniczenia (NC, ND).

### 4. Cudze materiały użyte za zgodą
- Czy jest zgoda autora (najlepiej na piśmie, wiadomość też się liczy)? Zakres: gdzie, jak długo, w jakiej formie.
- Credits: imię/nick autora + link (np. IG) w widocznym miejscu.
- Czy autor wie, gdzie i jak materiał jest użyty?

### 5. Zasoby zewnętrzne a RODO
- Każde żądanie do serwera strony trzeciej (fonty, skrypty, embeddy, mapy) przekazuje IP użytkownika.
- Zasada: self-hosting albo zgoda użytkownika przed załadowaniem.
- Odniesienie: LG München I, 20.01.2022, 3 O 17493/20 (Google Fonts, IP = dane osobowe).
- Nie cytuj nowszych orzeczeń ani opinii bez sprawdzenia źródła.
- Polska: stosuj RODO (po angielsku GDPR), organem nadzorczym jest UODO. W raportach dla polskich projektów pisz "RODO", a zgodność sprawdzaj z RODO i prawem polskim (np. przepisy o plikach cookies i podobnych technologiach), nie tylko z angielskim tekstem GDPR. Przed podaniem numerów artykułów zweryfikuj aktualne polskie przepisy.

### 6. Proponowane poprawki
Po raporcie zaproponuj konkretne poprawki. Nigdy nie wprowadzaj ich bez zgody użytkownika.
- Zdalny font -> pobierz z oficjalnego źródła, woff2, lokalny @font-face z font-display: swap, usuń zdalny link/@import.
- Trzymaj plik licencji (np. OFL.txt) obok plików fontów.
- Brak credits -> przygotuj linijkę (imię + link) i miejsce umieszczenia.
- Niezweryfikowane CC0 -> wypisz, jakie dowody zebrać.

### Wynik
Tabela: Asset | Źródło | Licencja/zgoda | Credits | Zewn. żądania | Status (✅/⚠️/❌) | Akcja.
Potem: co blokuje oddanie, co poprawić najpierw, proponowane poprawki.

### Zasady
- Nieznane źródło lub brak zgody = ❌.
- Nigdy nie zgaduj licencji: pisz "niezweryfikowane".
- To nie porada prawna. Przy wątpliwościach prawnik.
