# ESTK – Système d'automatisation et de gestion des dossiers étudiants

Application web destinée à faciliter le traitement des dossiers d'inscription : import de fiches, traitement d'images, OCR, détection de cases, validation humaine, stockage et génération de notifications PDF.

## Fonctionnalités
- Import de fiches PDF et images.
- Prétraitement et alignement des fiches avec OpenCV.
- Détection des filières et des pièces justificatives.
- Extraction de texte par OCR local (selon les moteurs installés).
- Vérification/correction humaine avant enregistrement.
- Stockage via SQLAlchemy avec SQLite local ou MySQL configuré.
- Génération de notifications PDF.

## Technologies
Python, FastAPI, Uvicorn, SQLAlchemy, Pydantic, OpenCV, NumPy, Pillow, RapidOCR, Tesseract, pypdfium2, pdf2image et ReportLab. Interface : HTML, CSS et JavaScript.

## Prérequis
- Python 3.10 à 3.12 (vérifier la compatibilité des dépendances OCR).
- Pour MySQL : serveur MySQL disponible et un utilisateur disposant des droits nécessaires.
- Pour le moteur Tesseract : installer aussi le programme Tesseract sur le système.

## Installation
```bash
python -m venv .venv
# Windows : .venv\\Scripts\\activate
# macOS/Linux : source .venv/bin/activate
pip install -r requirements.txt
```

Par défaut, l'application utilise une base SQLite locale. Pour utiliser MySQL, copiez `.env.example` vers `.env`, puis remplacez `USERNAME` et `PASSWORD` par vos propres identifiants. **Ne publiez jamais le fichier `.env`.**

## Démarrage
```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```
Ouvrir ensuite http://127.0.0.1:8000.

## Données et confidentialité
Ne versionnez jamais de vrais dossiers étudiants, scans, données personnelles, fichiers `.env`, bases de données locales ou PDF générés. Utilisez uniquement des données de démonstration anonymisées.

## Limites
La reconnaissance des écritures manuscrites peut être imparfaite. Les champs extraits doivent être vérifiés par un agent avant leur validation.
