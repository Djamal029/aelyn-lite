# Consignes pour GitHub Copilot : AELYN lite

Ce dépôt est **la version publique d'AELYN**, celle que n'importe qui peut installer sur son PC.
L'instance privée de l'auteur (caméras, Raspberry Pi, télé) vit ailleurs et n'est pas concernée.
Tout ce que tu écris ici doit fonctionner chez un inconnu, sans le matériel de l'auteur.

## Le produit

AELYN est un assistant personnel en français qui tourne en local :

- **mails** : lister les non lus, trier, résumer, préparer une réponse que l'utilisateur valide ;
- **carrière** : chercher des offres d'emploi, préparer CV et lettres ;
- **conversation** : texte et voix (mot d'activation « Éline ») ;
- **télé** : Netflix, YouTube, volume (optionnel).

## Architecture

- `src/backend/` : workspace `uv` (Python 3.11+), un paquet par agent :
  `core` (config, LLM, base de données), `email-agent`, `conversational-agent`, `career-agent`,
  `media-agent`, `security-agent`, `aelyn-api` (FastAPI, le point d'entrée HTTP).
- `src/frontend/web/` : React + TypeScript + Vite, CSS modules, thèmes dans `src/styles/tokens.css`.
  `VITE_LITE_MODE=true` masque les sections qui demandent du matériel (caméras, sécurité).
- LLM : Ollama en local (`llama3.2:3b` par défaut), appelé via `core/src/aelyn/core/llm.py`.

## Commandes

```bash
cd src/backend && uv sync && uv run pytest -q         # tests Python
cd src/frontend/web && npm ci && npm run build         # typage + build
cd src/frontend/web && npm run lint                    # oxlint
```

Lance les tests concernés avant de proposer une pull request, et ajoute un test pour chaque correction.

## Règles du projet (à respecter strictement)

1. **Déterministe d'abord.** Une commande sans ambiguïté (« vérifie mes mails », « lance Netflix »,
   « monte le son ») passe par des expressions régulières (`fast_router.py`, `media_router.py`), jamais par
   le LLM. Le LLM ne sert qu'aux phrases libres. Les commandes télé ne doivent **jamais** venir du LLM.
2. **Rien n'est envoyé sans validation.** Aucun mail, aucune candidature ne part sans un clic explicite
   de l'utilisateur.
3. **Le LLM reste petit.** Pas plus de 2,5 Go de VRAM : garder `num_ctx` plafonné par `LLM_NUM_CTX_MAX`,
   ne pas imposer de modèle plus gros. Le cœur doit fonctionner même sans GPU.
4. **Pas de SQL écrit à la main.** Utiliser SQLAlchemy et Alembic. Les `PRAGMA` SQLite restent dans un seul module.
5. **Aucune donnée personnelle.** Ne jamais committer `.env`, `profil.json`, `data/`, un CV, une adresse mail
   ou un numéro réels. Les exemples utilisent des données fictives (`profil.example.json`, `.env.example`).
6. **Pas de secret** dans le code, les tests ou les logs.
7. **Interface en français**, l'assistant **tutoie** l'utilisateur. Pas de tiret cadratin (« — ») ni de
   double tiret (« -- ») dans les textes affichés ou les documents.
8. **Mobile.** Champs de saisie à 16 px minimum (sinon iOS zoome), aucun débordement horizontal,
   zones tactiles d'au moins 44 px, respect de `prefers-reduced-motion`.
9. **Design.** Utiliser les variables de `tokens.css` (jamais de couleur en dur), titres en Instrument Serif,
   texte en Inter, chiffres en JetBrains Mono. Un état ne se lit jamais à la couleur seule : toujours un libellé.
10. **Petites pull requests.** Une PR = un sujet, avec une description en français qui dit quoi, pourquoi
    et comment c'est testé.

## Hors périmètre

- Caméras, reconnaissance faciale, Raspberry Pi, Tailscale : propres à l'instance privée, ne pas les
  rendre obligatoires ici.
- Toute collecte qui contourne un CAPTCHA, une connexion ou les conditions d'un site.
