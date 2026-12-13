# A.B Solutions — Open Source

Outils open source pour la **création vidéo programmatique**, la **prospection B2B locale** et le **développement web pour artisans & TPE**.

---

## Projets principaux

### 1. [AB Motion Studio](https://github.com/berrabahabdelmalek-bit/ab-motion-studio) (`v0.4.0` · MIT)
Moteur de **motion design programmatique local et déterministe** (0 € d'abonnement) : **41 styles** répartis sur Python (`Pillow`/`NumPy`/`OpenCV`), HTML5/SVG et Three.js/GLSL, avec skins globaux (`--skin`), voix off naturelle **Rémy** (Kokoro / Edge-TTS), médias réels (`media_broll.py`), CLI `ab-motion`, `Dockerfile`, pont Playwright → FFmpeg, audio/beat-sync (`librosa`) et contrôle qualité automatisé.

![Aperçu AB Motion Studio](https://raw.githubusercontent.com/berrabahabdelmalek-bit/ab-motion-studio/main/docs/preview_styles.gif)

```bash
git clone https://github.com/berrabahabdelmalek-bit/ab-motion-studio.git
cd ab-motion-studio && pip install -e .
python -m unittest discover -s tests -p "test_unit_ci.py" -v
```

---

### 2. [AB Prospect Radar](https://github.com/berrabahabdelmalek-bit/ab-prospect-radar) (`v0.3.0` · MIT)
Outil local de **prospection B2B géolocalisée** croisant l'API publique française **SIRENE** et **OpenStreetMap (Overpass)**, avec audit technique automatisé des sites web, carte Leaflet, vue tableau, Kanban, relances, exports CSV/JSON, durcissement sécurité (XSS/SSRF/SMTP), `Dockerfile` et générateur de maquette PNG.

![Aperçu AB Prospect Radar](https://raw.githubusercontent.com/berrabahabdelmalek-bit/ab-prospect-radar/main/docs/preview_kanban.png)

```bash
git clone https://github.com/berrabahabdelmalek-bit/ab-prospect-radar.git
cd ab-prospect-radar && pip install -r requirements.txt
python -m backend.seed_demo
uvicorn backend.main:app --host 127.0.0.1 --port 8001
```

---

### 3. [AB Solutions Templates](https://github.com/berrabahabdelmalek-bit/ab-solutions-templates) (`v0.3.0` · MIT)
Collection de templates vitrines pour artisans, commerces locaux et TPE (menuiserie, plombier, coiffeur) :
- **HTML5 / CSS3 pur** optimisé SEO local (`Schema.org`, Open Graph) avec CLI `personnaliser.py`
- **React 18 + TypeScript + Tailwind + Framer Motion** (vitrine + 8 démos métiers)
- **Générateur Python local** multi-thèmes sécurisé avec mode fallback sans clé API

---

## Contribuer

Chaque dépôt dispose de ses guides `CONTRIBUTING.md`, `SECURITY.md`, de tests automatisés et d'une CI GitHub Actions. Les retours, issues et Pull Requests sont les bienvenus.
