# Quiz

Petit quiz interactif en HTML, CSS et JavaScript. Les questions et la correction viennent d'une API que j'ai écrite en Python (Flask) : [quiz-api](https://github.com/Zorojuro6/quiz-api).

Site en ligne : https://zorojuro6.github.io/quiz/

## Fonctionnalités

- Une question à la fois, avec son numéro (« Question 1 sur 3 »)
- Un bouton par choix de réponse, créé à partir des données reçues de l'API
- La bonne réponse n'est jamais envoyée avant la réponse du joueur : chaque réponse est corrigée par le serveur
- Les réponses sont bloquées après un clic
- Bouton « Question suivante », puis écran de fin avec le score et un message selon le résultat
- Bouton « Rejouer »
- Utilisable entièrement au clavier (`Tab` et `Entrée`), avec le focus déplacé automatiquement
- Message « Chargement des questions… » pendant l'attente de l'API
- Messages d'erreur si l'API ne répond pas

## Comment ça marche

```
Navigateur (ce dépôt)  ──GET /questions──▶  API Flask hébergée sur Render
                       ◀── questions ──────  (sans les bonnes réponses)
                       ──POST /reponse───▶
                       ◀── correct, bonne ─
```

L'adresse de l'API est la constante `API` en haut de `script.js`.

## Utilisation

En ligne, il suffit d'ouvrir le lien du site.

En local, il faut un petit serveur, car `fetch` est bloqué quand la page est ouverte en double-clic (`file://`) :

1. Cloner le dépôt :
   ```
   git clone https://github.com/Zorojuro6/quiz.git
   cd quiz
   ```
2. Ouvrir le dossier dans VS Code, puis clic droit sur `index.html` et « Open with Live Server ». La page doit s'ouvrir sur le **port 5500**.

Le port compte : l'API n'autorise que `127.0.0.1:5500`, `localhost:5500` et le site publié. Un autre port (`py -m http.server 8000`, par exemple) sera refusé par le navigateur.

## Modifier les questions

Les questions ne sont plus dans ce dépôt. Elles se trouvent dans le fichier `questions.json` du dépôt [quiz-api](https://github.com/Zorojuro6/quiz-api). Après un `git push` sur `main`, Render redéploie l'API et le quiz utilise les nouvelles questions, sans rien changer ici.

## Structure

```
quiz/
├── index.html   # structure de la page
├── style.css    # styles (thème sombre, focus visible)
└── script.js    # logique du quiz et appels à l'API
```

## Limites connues

- Le quiz ne fonctionne pas sans l'API : si elle est arrêtée, il affiche « Impossible de charger les questions. »
- L'API est sur l'offre gratuite de Render : après un temps d'inactivité, elle se met en veille, et la première requête peut prendre environ une minute
- Ne fonctionne pas en double-clic sur `index.html`
- En local, uniquement avec Live Server sur le port 5500 (voir Utilisation)
- L'adresse de l'API est écrite dans `script.js` : en changer demande de modifier le code
- Trois questions seulement, toujours dans le même ordre
- Le score n'est pas conservé : recharger la page recommence la partie
- Testé uniquement dans Chrome

## Améliorations possibles

- Mélanger l'ordre des questions
- Afficher un message plus précis quand l'API est en veille
- Ajouter des catégories de questions
- Garder le meilleur score dans le navigateur
