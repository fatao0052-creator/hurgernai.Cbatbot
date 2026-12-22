# HURGERNAI Chatbot

Interface web responsive en français pour un assistant IA.

## Fichiers
- `index.html` : structure de l'application.
- `style.css` : interface sombre violet et responsive.
- `script.js` : conversations et appel API.

## Connexion de l'IA
L'interface envoie les messages en POST vers `/api/chat` avec ce format :

```json
{ "message": "Bonjour" }
```

L'API doit répondre avec :

```json
{ "reply": "Bonjour ! Comment puis-je vous aider ?" }
```

## Déploiement
Importer ce dépôt dans Vercel. Pour obtenir de vraies réponses, ajouter ensuite un fichier serveur `api/chat.js` et configurer la clé API comme variable d'environnement dans Vercel. Ne jamais mettre une clé secrète dans les fichiers du navigateur.