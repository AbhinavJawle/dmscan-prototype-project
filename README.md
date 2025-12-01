# 🛒 dmScan: Retail Receipt Intelligence

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![AI](https://img.shields.io/badge/AI-Google_Gemini-4285F4?style=flat&logo=google&logoColor=white)

https://dm-scan.streamlit.app/

## 🛍️ Das Business-Szenario (Omnichannel)

Kunden kaufen oft offline in der Filiale, nutzen aber die App für Services. Das Problem: Der Papier-Kassenbon ist eine "tote Daten-Sackgasse".
Kunden verlieren den Überblick über Offline-Ausgaben, können Produkte schwer nachbestellen und Retouren erfordern oft noch den physischen Zettel.

## 🚀 Die Lösung: SmartScan Prototyp

**dmScan** ist ein technischer Prototyp für eine "Scan & Save"-Funktion innerhalb einer Retail-App (wie _Mein dm_).
Die Anwendung nutzt **Computer Vision (Multimodale LLMs)**, um unstrukturierte Papierbons in Sekunden zu digitalisieren.

**Der Mehrwert:**

- **Nahtloses Erlebnis:** Offline-Käufe landen automatisch im digitalen Kundenkonto.
- **Daten-Struktur:** Aus "Bildpixeln" werden strukturierte JSON-Daten (Produktname, Preis, Menge).

## 🛠️ Tech Stack

- **Core Logic:** Python (Rapid Prototyping)
- **UI/Frontend:** Streamlit (Web Interface)
- **AI Engine:** Google Gemini Flash (Vision API für Belegerkennung)
- **Data Handling:** Pandas & JSON Parsing

## ✨ Features für den Handel

- **Produkt-Erkennung:** Identifiziert Artikelnamen und Preise auch bei zerknitterten Belegen.
- **Währungs-Agnostisch:** Funktioniert für dm-Märkte in verschiedenen Ländern (€, etc.) durch automatische Symbol-Erkennung.
- **Privacy by Design:** API-Keys werden isoliert verwaltet; keine dauerhafte Speicherung der Bilder im Prototyp.
- **Export-Ready:** Daten können als CSV exportiert werden (Simulation einer Datenbank-Integration für Loyalty-Punkte).

## ⚙️ Installation & Local Run

1.  **Repository klonen**

    ```bash
    git clone [https://github.com/DEIN_USERNAME/dmscan.git](https://github.com/DEIN_USERNAME/dmscan.git)
    cd dmscan
    ```

2.  **Dependencies installieren**

    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Setup**
    Erstelle eine `.env` Datei:

    ```text
    GEMINI_API_KEY=dein_api_key
    ```

4.  **Starten**
    ```bash
    streamlit run app.py
    ```

## 📈 Vision & Roadmap (Mögliche Erweiterungen)

- [ ] **Loyalty-Link:** Automatische Berechnung von PAYBACK-Punkten basierend auf den extrahierten Summen.
- [ ] **Smart Reorder:** "Ein-Klick-Nachbestellung" der erkannten Produkte im Onlineshop.
- [ ] **Digitale Retoure:** Generierung eines QR-Codes für die kassenlose Rückgabe in der Filiale.
