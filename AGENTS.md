# Akasha Protokoll (OP)

Transkriberar möten lokalt med svensk taligenkänning (Pianissimo eller KB-Whisper) och talaruppdelning.
Webbsida på `http://127.0.0.1:8611` från en Flask-tjänst i `app/`. Program för Mac och Windows. Publikt repo,
Apache-2.0. Det här är den öppna delen (OP) av Akasha Protokoll Enterprise.

## Köra och testa

- Starta tjänsten utan programmet: `python app/start.py` (port via `PORT`, inställningar i `.env`).
- Enhetstester, behöver inga modeller: `python -m unittest discover -s tester`
  (i venv: `venv/Scripts/python` på Windows, `venv/bin/python` på Mac).
- Mac från Terminal: `bash mac/installera.sh`, prov efteråt med `bash halsokoll/prov.sh` (sista raden `PROV: OK`).
- Programmen byggs i GitHub Actions (`mac-app.yml`, `windows-app.yml`). Testerna (`tester.yml`) körs på
  Linux, Windows och macOS vid varje push till `main`.

## Rör inte

- Lyssna bara på `127.0.0.1`. Inga inspelningar eller texter får lämna datorn.
- Modellerna hämtas med låst version och sha256 (`app/modeller.py`). Ändra inte utan ny kontrollsumma.
- `modeller/`, `venv/` och riktiga inspelningar checkas inte in. Testljuden i `testljud/` är från FLEURS.
- Licenser: varje ny del i programmen ska med i `paketering/licenstexter` och kontrolleras av
  `paketering/kontrollera_licenser.py`.
- Inga spärrar för att gynna PRO. Det PRO säljer byggs i det privata repot, aldrig som gräns här.
- Tilläggskontakten i `app/tillagg.py` används av PRO. Ändra den bakåtkompatibelt.

## Mer

- `README.md`: installation, inställningar och felsökning.
- `docs/TEKNIK.md`: hur det fungerar inuti, byggena och utvärderingen.
- Planen för hela lösningen: `PLAN.md` i det privata `akasha-protokoll-enterprise`.
