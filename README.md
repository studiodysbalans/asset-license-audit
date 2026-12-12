# asset-license-audit

**PL** · [EN](#english)

Skill dla Claude: audyt licencji assetów i uczciwości wobec twórców przed oddaniem lub publikacją projektu.

## Co robi

Przechodzi przez projekt i sprawdza, czy to, z czego korzystasz, jest legalne, bezpieczne i uczciwe wobec autorów:

- **Fonty**: licencja, zakres użycia (web, aplikacja, druk), możliwość rozpowszechniania plików, self-hosting zamiast CDN.
- **Muzyka i SFX (np. CC0)**: źródło, data pobrania, dowód licencji, wymogi atrybucji.
- **Cudze materiały użyte za zgodą**: zakres zgody, credits (imię + link), wiedza autora o sposobie użycia.
- **Zasoby zewnętrzne a RODO**: żądania do serwerów stron trzecich (np. Google Fonts ładowane z Google) przekazują adres IP użytkownika. Skill wykrywa je w kodzie i proponuje self-hosting albo zgodę.

Wynik to tabela statusów (✅ / ⚠️ / ❌) z konkretną akcją przy każdym assecie oraz lista tego, co blokuje oddanie lub publikację. Poprawki skill tylko **proponuje**. Nic nie zmienia bez Twojej zgody.

## Instalacja

**Claude Code** (PowerShell, Windows):

```powershell
git clone https://github.com/studiodysbalans/asset-license-audit "$HOME\.claude\skills\asset-license-audit"
```

Linux / macOS:

```bash
git clone https://github.com/studiodysbalans/asset-license-audit ~/.claude/skills/asset-license-audit
```

Skill tylko dla jednego projektu: sklonuj do `.claude/skills/asset-license-audit` w folderze projektu.

**Claude.ai / aplikacja Claude**: spakuj folder `asset-license-audit` (z `SKILL.md` w środku) do pliku `.zip` i wgraj w ustawieniach, w sekcji Skills. Nazwa sekcji w interfejsie może się zmieniać.

## Użycie

Po instalacji skill uruchamia się sam, gdy napiszesz np.:

- „audyt licencji assetów"
- „czy mogę tego użyć komercyjnie?"
- „sprawdź fonty przed oddaniem projektu klientowi"

Możesz podać folder projektu albo listę assetów i planowane użycie (klient, web, druk, social, publiczne repo).

## Zakres i ograniczenia

- To narzędzie pomocnicze, **nie porada prawna**. Przy wątpliwościach skonsultuj się z prawnikiem.
- Skill nie zgaduje licencji. Gdy czegoś nie da się potwierdzić, zapisuje „niezweryfikowane" i traktuje jako ❌.
- Odniesienia do orzecznictwa i przepisów (w tym RODO i prawa polskiego) trzeba zweryfikować w aktualnych źródłach przed powołaniem się na nie.

## Struktura repozytorium

```
asset-license-audit/
├── SKILL.md    # instrukcja skilla (PL + EN)
├── LICENSE     # licencja MIT
└── README.md   # ten plik
```

## Licencja

[MIT](LICENSE) © Łukasz Grochólski-Grabau / Studio ÐysBalans.

## Kontakt

Studio ÐysBalans · kontakt@dysbalans.dev · [github.com/studiodysbalans](https://github.com/studiodysbalans)

---

## English

[PL](#asset-license-audit) · **EN**

A Claude skill that audits asset licenses and fairness to creators before you deliver or publish a project.

### What it does

It walks through a project and checks that what you use is legal, safe, and fair to the people whose work it is:

- **Fonts**: license, scope of use (web, app, print), whether the files may be redistributed, self-hosting instead of a CDN.
- **Music and SFX (e.g. CC0)**: source, download date, proof of the license, attribution requirements.
- **Third-party material used with permission**: scope of consent, credits (name + link), whether the author knows how it is used.
- **External resources and GDPR**: requests to third-party servers (e.g. Google Fonts loaded from Google) send the visitor's IP address. The skill finds them in code and proposes self-hosting or consent.

The output is a status table (✅ / ⚠️ / ❌) with a concrete action per asset, plus a list of what blocks delivery or publication. The skill only **proposes** fixes. It changes nothing without your confirmation.

### Installation

**Claude Code** (PowerShell, Windows):

```powershell
git clone https://github.com/studiodysbalans/asset-license-audit "$HOME\.claude\skills\asset-license-audit"
```

Linux / macOS:

```bash
git clone https://github.com/studiodysbalans/asset-license-audit ~/.claude/skills/asset-license-audit
```

For a single project only: clone into `.claude/skills/asset-license-audit` inside the project folder.

**Claude.ai / Claude app**: zip the `asset-license-audit` folder (with `SKILL.md` inside) and upload it in the Skills section of the settings. The section name in the interface may change.

### Usage

Once installed, the skill triggers on prompts such as:

- "license audit"
- "can I use this commercially?"
- "check the fonts before I hand the project to the client"

You can point it at a project folder or give a list of assets and the intended use (client, web, print, social, public repo).

### Scope and limitations

- This is a helper tool, **not legal advice**. When in doubt, ask a lawyer.
- The skill never guesses a license. When something cannot be confirmed, it records "not verified" and treats it as ❌.
- Case law and legal references (including GDPR and Polish law) must be verified against current sources before you rely on them.

### Repository structure

```
asset-license-audit/
├── SKILL.md    # the skill instructions (PL + EN)
├── LICENSE     # MIT license
└── README.md   # this file
```

### License

[MIT](LICENSE) © Łukasz Grochólski-Grabau / Studio ÐysBalans.

### Contact

Studio ÐysBalans · kontakt@dysbalans.dev · [github.com/studiodysbalans](https://github.com/studiodysbalans)
