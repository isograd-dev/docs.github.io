---
layout: question-manual
---

# Vidéos d'introduction

Une **vidéo d'introduction** est une vidéo présentée au candidat sur l'**écran de début** d'un test, avant la première question : un mot d'accueil, les consignes de l'épreuve, une présentation des outils que le candidat va utiliser.

Les vidéos d'introduction se gèrent en **deux temps** :

1. Vous **déposez** la vidéo dans ce module, une seule fois.
2. Vous la **sélectionnez** dans chaque test qui doit la présenter — une même vidéo peut servir à plusieurs tests.

Une vidéo a **une langue**, et n'est proposée que dans les tests de cette langue.

Accédez à la page via le menu **Vidéos d'introduction**. Ce menu est affiché à l'**administrateur principal** du compte.

![Page "Vidéos d'introduction"](img/01-liste-videos.png)

Le tableau liste les vidéos avec leur **ID**, leur **description** et leur **langue**. **Exporter vers Excel**, dans la barre d'actions, télécharge la liste.


## Ajouter une vidéo {#ajouter-une-video}

L'ajout se fait en **deux étapes** : déclaration de la langue, puis description de la vidéo et dépôt du fichier.

### Étape 1 — Déclaration

1. Depuis la page **Vidéos d'introduction**, cliquez sur **Ajouter une vidéo** dans la barre d'actions.

    ![Fenêtre de création d'une vidéo](img/02-modal-creation.png)

2. Choisissez la **langue** de la vidéo, parmi les langues de votre compte.
3. Cliquez sur **Enregistrer**. La plateforme crée la fiche et l'ouvre.

> ⚠️ **Langue verrouillée** — Elle ne peut plus être modifiée une fois la fiche créée. Si vous vous êtes trompé de langue, supprimez la vidéo et recréez-la.

### Étape 2 — Description et fichier

![Fiche d'une vidéo sans fichier](img/03-fiche-video.png)

Carte **Détails** :

- **Langue** — en lecture seule (définie à la création).
- **Description** — le nom sous lequel la vidéo est proposée dans les tests. Choisissez un libellé qui distingue vos vidéos : *« Accueil — concours d'entrée 2027 »* plutôt que *« Vidéo 1 »*. Cliquez sur **Enregistrer** pour le sauvegarder.
- Lorsque la vidéo est utilisée, la ligne **« Cette vidéo est utilisée dans les tests suivants : »** énumère les tests concernés.

Carte **Fichier vidéo** :

- **Glissez-déposez** le fichier dans la zone, ou **cliquez** sur la zone pour le choisir sur votre ordinateur. Le transfert démarre aussitôt et sa progression est affichée.
- Une fois le fichier transféré, un **lecteur** apparaît en haut de la page pour contrôler la vidéo, et un bouton **Supprimer la vidéo** apparaît sous la zone.

![Fiche d'une vidéo une fois le fichier déposé](img/04-video-deposee.png)


## Format du fichier {#format-du-fichier}

| Propriété | Attendu |
|---|---|
| Conteneur | **MP4** (`.mp4`) — seul format accepté |
| Vidéo | **H.264** |
| Audio | **AAC** |

Un fichier portant une autre extension est refusé avec le message « Seuls les fichiers MP4 sont acceptés. » ; il en va de même d'un fichier renommé en `.mp4` qui n'est pas un MP4.

> 💡 **Taille et durée** — Le fichier est envoyé directement au service de stockage, sans limite de taille stricte, mais le candidat doit le charger avant son test : gardez une vidéo courte (une à trois minutes) et compressez-la (720p suffit pour une personne face caméra ou un enregistrement d'écran).

> 💡 **Vidéo dans un autre format** — Exportez-la en MP4 H.264 / AAC depuis votre outil de montage. C'est le format lu par tous les navigateurs, y compris le navigateur sécurisé des tests surveillés.


## Remplacer ou retirer le fichier {#remplacer-ou-retirer-le-fichier}

- **Remplacer** — déposez un nouveau fichier dans la zone : il prend la place du précédent, dans tous les tests qui utilisent la vidéo.
- **Retirer** — cliquez sur **Supprimer la vidéo**. Le fichier est retiré **immédiatement, sans confirmation** ; la fiche est conservée, et la vidéo n'est plus proposée dans les tests tant qu'un nouveau fichier n'a pas été déposé.

> ⚠️ **Vidéo utilisée par des tests** — Retirer le fichier d'une vidéo sélectionnée dans un test laisse ce test sans vidéo à lire. Remplacez le fichier plutôt que de le retirer.


## Associer une vidéo à un test {#associer-a-un-test}

1. Ouvrez le test depuis le menu **Tests** (voir **[Tests](/ai/fr/question-module/test-forms/)**).
2. Allez dans l'onglet **Écrans de début et de fin**.
3. Dans **Vidéo d'introduction**, sélectionnez la vidéo. La liste propose les vidéos **de la langue du test** qui **ont un fichier** ; **Pas de vidéo d'introduction** retire la vidéo du test.

    ![Onglet « Écrans de début et de fin » d'un test avec une vidéo d'introduction](img/05-test-video-introduction.png)

4. Le bouton **œil** à côté de la liste (**Voir la vidéo**) lit la vidéo sélectionnée dans une fenêtre, pour contrôler votre choix.

    ![Aperçu de la vidéo d'introduction depuis le test](img/06-apercu-video.png)

5. Cliquez sur **Enregistrer**.

> 💡 **Une vidéo n'apparaît pas dans la liste ?** — Vérifiez que sa langue est celle du test, et que son fichier a bien été déposé.


## Ce que voit le candidat {#ce-que-voit-le-candidat}

Lorsqu'un test a une vidéo d'introduction, son écran de début s'intitule **« Veuillez regarder ces informations importantes »** et présente la vidéo, avec ses commandes de lecture, au-dessus du **message de début** du test. Le candidat lit la vidéo, puis démarre le test avec le bouton de la page.

La vidéo n'est **pas obligatoire** : un candidat qui démarre le test avant la fin de la vidéo voit la fenêtre **« La vidéo n'est pas terminée »**, qui lui rappelle que la vidéo contient des informations importantes et lui propose **Regarder la vidéo d'introduction** ou de démarrer le test malgré tout.

Utilisez **Enregistrer & essayer votre test**, dans l'en-tête du test, pour voir l'écran de début comme un candidat.


## Filtres {#filtres}

Le panneau **Filtres** propose :

- **Rechercher** — texte libre sur la description.
- **Langue** — langue des vidéos. La liste s'ouvre sur les vidéos en anglais : sélectionnez une autre langue, ou **Toutes les langues**.

La colonne **Description** peut être triée.


## Supprimer une vidéo {#supprimer-une-video}

1. Sur la ligne de la vidéo, cliquez sur l'icône **Supprimer**.
2. Confirmez sur la page qui s'ouvre. La fiche et son fichier sont supprimés.

> ⚠️ **Vidéo utilisée par des tests** — La suppression est **refusée** avec le message « Cette vidéo ne peut pas être supprimée car elle est utilisée dans les tests suivants : » suivi de leurs noms. Sélectionnez d'abord une autre vidéo (ou **Pas de vidéo d'introduction**) dans ces tests, puis réessayez.


## Bonnes pratiques {#bonnes-pratiques}

- **Une vidéo par langue** : une vidéo n'est proposée que dans les tests de sa langue. Pour un test proposé en français et en anglais, déposez une vidéo pour chacune.
- **Décrivez le contenu, pas le fichier** : la description est ce que vous lirez dans la liste d'un test, des mois plus tard.
- **Restez bref** : le candidat regarde la vidéo juste avant un test chronométré. Dites ce qui est propre à ce test ; les consignes générales ont leur place dans le message de début.
- **Ne mettez rien dans la vidéo qui change souvent** (dates, numéros de salle) : remplacer le fichier touche tous les tests qui utilisent la vidéo.
- **Contrôlez le résultat comme un candidat** avec **Enregistrer & essayer votre test** après avoir associé la vidéo.
