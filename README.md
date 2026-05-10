# Stethoscope Connecte ESP32 + INMP441

Prototype de stethoscope connecte base sur un microphone MEMS INMP441, une carte ESP32 et une application Python de traitement temps reel. Le systeme capture des sons cardiaques et pulmonaires via I2S, transmet les echantillons bruts vers un PC par USB/UART ou Bluetooth Classic SPP, puis applique un filtrage numerique pour ecoute, visualisation et export WAV.

> Statut : prototype de recherche et d'integration. Ce projet n'est pas un dispositif medical certifie et ne doit pas etre utilise pour etablir un diagnostic.

## Fonctionnalites

- Acquisition audio numerique avec INMP441 via I2S.
- Transmission brute vers PC par port serie USB a 921600 bauds.
- Variante sans fil avec Bluetooth Classic SPP.
- Traitement Python pour deux usages :
  - PCG : sons cardiaques, filtrage typique 40-350/480 Hz.
  - Sons pulmonaires : filtrage typique 80-900 Hz.
- Lecture audio temps reel avec `sounddevice`.
- Visualisation temporelle avec `matplotlib`.
- Sauvegarde des signaux filtres en WAV mono 16 bits.

## Architecture

```text
Pavillon stethoscopique
        |
Microphone MEMS INMP441
        |
Bus I2S : BCLK / WS / SD
        |
ESP32
        |
USB UART ou Bluetooth SPP
        |
PC Python
        |
File de reception -> filtrage DSP -> lecture audio -> graphe -> fichier WAV
```

## Materiel

| Element | Role |
| --- | --- |
| ESP32 | Maitre I2S, acquisition et passerelle de communication |
| INMP441 | Microphone MEMS numerique I2S |
| Stethoscope mecanique | Couplage acoustique avec le corps |
| PC Windows | Traitement, ecoute, affichage et enregistrement |

### Brochage utilise

| INMP441 | ESP32 |
| --- | --- |
| WS / LRC | GPIO25 |
| SD / DOUT | GPIO32 |
| SCK / BCLK | GPIO33 |
| VDD | 3V3 |
| GND | GND |

## Installation rapide

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Compiler ensuite le sketch ESP32 voulu avec Arduino IDE ou PlatformIO :

- USB serie : `extraction de son cardiaque et pulmonaire/code/esp32/esp_transiver_to_pythom/esp_transiver_to_pythom.ino`
- Bluetooth SPP : `extraction de son cardiaque et pulmonaire avec bluetooth/code/esp32_to_pc_bluetooth/esp32_to_pc_bluetooth.ino`

## Utilisation

### Mode USB serie

1. Flasher le sketch USB sur l'ESP32.
2. Identifier le port COM de l'ESP32.
3. Lancer un script Python :

```powershell
python "extraction de son cardiaque et pulmonaire\code\python\ch_cardiaque.py"
python "extraction de son cardiaque et pulmonaire\code\python\ch_poumons.py"
```

### Mode Bluetooth SPP

1. Flasher le sketch Bluetooth.
2. Appairer le PC avec le peripherique `ESP32-LUNG`.
3. Ouvrir le port COM SPP cree par Windows.
4. Lancer un script Bluetooth :

```powershell
python "extraction de son cardiaque et pulmonaire avec bluetooth\code\python\son cardiaque\PCG (cœur) — Bluetooth SPP.py"
python "extraction de son cardiaque et pulmonaire avec bluetooth\code\python\son pulmonaire\Lungs (respiration) — Bluetooth SPP.py"
```

Note : les chemins reels du projet contiennent des accents. Si le terminal ne les gere pas correctement, renommer les scripts avec des noms ASCII est recommande pour GitHub.

## Documentation

- Analyse technique complete : `docs/ANALYSE_TECHNIQUE.md`
- Guide d'installation : `docs/INSTALLATION.md`
- Preparation GitHub : `docs/GITHUB_PORTFOLIO.md`

## Confidentialite des donnees

Les enregistrements audio corporels peuvent etre consideres comme donnees sensibles. Les dossiers `data/`, les fichiers WAV et les captures issues de sessions experimentales ne doivent pas etre publies sans anonymisation, autorisation et contexte de consentement.

## Limitations connues

- Pas de protocole de trame avec horodatage, checksum ou detection de perte.
- Filtrage Python non optimise pour une latence audio stricte.
- Bluetooth SPP non chiffre applicativement et sans authentification forte dans la version actuelle.
- Absence de tests automatises et de validation clinique.
- Pas de schema electrique source ni de BOM versionnee dans l'arborescence actuelle.

## Licence

Code publie sous licence MIT. Les donnees experimentales et documents contenant des mesures ou images sensibles doivent etre geres separement.
