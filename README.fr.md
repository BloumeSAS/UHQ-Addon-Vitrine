[🇬🇧 English](README.md) · 🇫🇷 Français

# UHQ Addon — Vitrine

Page d'accueil **publique** pour [UHQ Panel OS](https://github.com/BloumeSAS/UHQ-Panel-OS) : quand l'addon est actif, la page `/` du panel devient une vitrine pour les visiteurs **non connectés** (les utilisateurs connectés gardent leur tableau de bord).

- Logo et nom du site (Paramètres → Général), thème du panel, FR / EN.
- **Catalogue par catégorie** avec prix, caractéristiques et stock — si l'addon [Orders](https://github.com/BloumeSAS/UHQ-Addon-Orders) est actif.
- **Pays disponibles** et nombre de pays par catégorie (d'après le pool réel du panel).
- **Simulateur de prix** : produit, quantité de Go, estimation de consommation (requêtes / jour).
- Avantages, étapes, FAQ, contact : textes modifiables depuis le panel (page *Vitrine*, réservée aux admins).

Fonctionne embarqué dans le panel (Extensions → Activer) ou en déploiement séparé (`docker-compose.yml`).

## Variables d'environnement
| Variable | Défaut | Rôle |
|---|---|---|
| `PORT` | `3106` | Port d'écoute |
| `PANEL_URL` | `http://localhost:8000` | URL du panel |
| `PANEL_API_KEY` | — | Clé API **maître** du panel (catégories, pays, sauvegarde) |
| `ORDERS_URL` | — | URL de l'addon Orders (catalogue) |
| `DB_PATH` | `./vitrine-data.json` | Fichier de configuration |

Licence MIT — © Bloume SAS

## 💛 Sponsors

UHQ Panel OS, ses extensions et BloumeID sont gratuits et open source. Les sponsors financent les serveurs de test, l'hébergement et le temps de développement.

<p align="center">
<a href="https://github.com/sponsors/BloumeSAS"><img src="https://uhq-panel-os-docs.bloume.fr/sponsors.svg" alt="Sponsors" width="800" /></a>
</p>

<p align="center">

[![Sponsor](https://img.shields.io/badge/Sponsor-BloumeSAS-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/BloumeSAS)

</p>

La liste se met à jour automatiquement depuis [GitHub Sponsors](https://github.com/sponsors/BloumeSAS) — voir [tous les sponsors et paliers](https://uhq-panel-os-docs.bloume.fr/sponsors). Contact : sponsor@bloume.fr

