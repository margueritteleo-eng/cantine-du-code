# 🍽️ La Cantine du Code — apprendre GitHub en 1 h

Ce dépôt est un **faux site de resto**. Il sert à une seule chose : apprendre GitHub en le cassant (pour de vrai, sans risque).

👉 **Le site est en ligne** : chaque modif fusionnée apparaît dessus en ~1 minute. Le lien est en haut à droite du dépôt (section *About*).

---

## Les 5 mots à connaître

| Mot GitHub | En vrai, c'est… |
|---|---|
| **Repository (repo)** | Le dossier partagé du projet, avec TOUT son historique. |
| **Commit** | Une sauvegarde + un message qui dit ce qu'on a changé. |
| **Branch (branche)** | Une copie de travail perso. On bosse dessus sans toucher au site. |
| **Pull Request (PR)** | « J'ai fini, tu valides ? » On demande à intégrer sa branche. |
| **Merge** | On valide : la branche est fusionnée dans `main` → le site change. |

> `main` = la version officielle, celle qui est en ligne. **On ne travaille jamais directement dessus.**

---

## Mission 1 — Entrer dans la cuisine (5 min)

1. Ouvre le mail d'invitation GitHub → **Accept invitation**.
2. Fais le tour du dépôt : clique sur `index.html`, puis sur **History** (en haut à droite du fichier). Tu vois chaque sauvegarde depuis le début.
3. Onglet **Issues** : ce sont les tâches à faire. Ta mission y est, avec ton prénom.

## Mission 2 — Ajouter ta carte dans l'équipe (15 min)

> Issue : *Elvis* → #1 · *Didier* → #2

1. Ouvre `index.html` → clique sur le **crayon ✏️** (*Edit this file*).
2. Sous la ligne `<!-- CARTE TONPRÉNOM ICI -->`, colle ça et adapte :
   ```html
   <div class="member">
     <strong>Ton prénom</strong>
     <span>Ton poste dans le resto</span>
   </div>
   ```
3. Bouton vert **Commit changes…**
   - Message : `Ajout de la carte de [ton prénom]`
   - Coche **Create a new branch for this commit and start a pull request**
   - Nom de branche : `carte-tonprenom`
4. **Propose changes** → dans la description écris `Closes #1` (ou `#2`) → **Create pull request**.
5. Attends que Léo valide. Puis recharge le site. 🎉

💡 Vous avez modifié le même fichier tous les deux… et pourtant **aucun problème**. Pourquoi ? Parce que vous n'avez pas touché aux mêmes lignes. Git sait fusionner ça tout seul.

## Mission 3 — La guerre du plat du jour (15 min)

> Issue #3. Vous la faites **en même temps**, chacun de votre côté.

- **Elvis** remplace `Lasagnes maison` par `Couscous royal`
- **Didier** remplace `Lasagnes maison` par `Burger double cheddar`

Même procédure que la mission 2 (branche `plat-elvis` / `plat-didier`, puis PR).

Le premier qui est fusionné passe tranquille. Le deuxième voit :
**⚠️ This branch has conflicts that must be resolved.**

C'est normal. Git ne sait pas qui a raison, il te demande de choisir :

1. Clique sur **Resolve conflicts**.
2. Tu vois ça :
   ```
   <<<<<<< plat-didier
         <p id="plat-du-jour">Burger double cheddar</p>
   =======
         <p id="plat-du-jour">Couscous royal</p>
   >>>>>>> main
   ```
   - En haut : **ta** version. En bas : celle qui est **déjà** dans `main`.
3. Garde la bonne ligne (ou invente un compromis), **supprime les 3 lignes de marqueurs** `<<<<<<<`, `=======`, `>>>>>>>`.
4. **Mark as resolved** → **Commit merge**. La PR redevient verte.

## Mission 4 — Revenir en arrière (5 min)

Le dernier plat du jour était une erreur ? On n'efface rien à la main, on **annule** :

1. Onglet **Pull requests** → filtre **Closed** → ouvre la dernière PR fusionnée.
2. Bouton **Revert** → une nouvelle PR qui annule tout est créée.
3. Fais-la valider → le site revient comme avant.

💡 L'annulation est elle-même dans l'historique. **Rien n'est jamais perdu.**
Pour voir un fichier tel qu'il était avant : ouvre-le → **History** → clique sur un ancien commit.

---

## Les 3 règles de la maison

1. **Jamais sur `main`.** Toujours une branche.
2. **Un commit = un changement clair**, avec un message qui le dit.
3. **Conflit = pas une erreur.** C'est Git qui te demande de trancher.
