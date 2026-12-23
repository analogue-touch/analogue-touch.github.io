# Analogue Touch

Le site d'**Analogue Touch** : des plugins audio gratuits, refaits d'après des machines analogiques,
avec l'aide d'une IA. Il est en ligne ici : https://analogue-touch.github.io

Le site est une régie de studio en pixel art, sur une seule page. On s'y déplace en cliquant sur les
machines : la caméra va jusqu'à elles. Le carnet de travail, posé sur la desserte, garde
l'installation, la méthode et le journal. Le site existe en français et en [anglais](https://analogue-touch.github.io/en/).

## Les plugins

| Plugin | État | Code et téléchargements |
|---|---|---|
| Grand-mère, un synthétiseur semi-modulaire | Bêta | [analogue-touch/grandmere](https://github.com/analogue-touch/grandmere) |
| Reine Mère, un second synthétiseur | En chantier, pas encore publié | bientôt |

Ils sont tous gratuits et libres. Si tu veux donner un coup de pouce, tu peux laisser un pourboire sur
ma page Ko-fi, « Touf - Analogue-touch ».

## Le voir en local

Dans un terminal ouvert dans ce dossier :

```sh
python -m http.server 8000
```

puis ouvrir http://127.0.0.1:8000.

## Comment il est fait

Une seule page, sans dépendance. La scène est dessinée par des programmes (une pièce posée en 3D puis
projetée, en 960 × 540) ; les voyages de la caméra sont des images rendues d'avance. `dc-autonome.js`
relie le balisage de la page à ses valeurs.

`index.html` est généré, et son générateur n'est pas dans ce dépôt : n'envoie donc pas de demande de
fusion dessus, [ouvre plutôt un ticket](https://github.com/analogue-touch/analogue-touch.github.io/issues),
et je corrigerai à la source.

## Un problème, une question

- Un souci avec un plugin : [ouvre un ticket sur le dépôt du plugin](https://github.com/analogue-touch/grandmere/issues).
- Un souci avec le site (faute, lien cassé, défaut d'affichage) : ouvre un ticket ici.

## Licences

- Le code (`index.html`, `dc-autonome.js`, `404.html`) : [GNU AGPL v3](LICENSE).
- Les images de `assets/` et les textes : [CC BY-SA 4.0](LICENSE-ASSETS.md).
- Les extraits sonores de `assets/` sont des rendus des plugins eux-mêmes, aux mêmes conditions que les images.

## Qui

Fait par Touf. Le code et les images sont faits avec Claude, une IA (d'Anthropic) ; j'écoute le son
et je relis les textes.

Les machines dont s'inspirent ces plugins appartiennent à leurs fabricants. Aucun lien avec eux.
