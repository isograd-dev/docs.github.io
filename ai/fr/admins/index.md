---
layout: admin-manual
---

# Gestion des administrateurs

Un **administrateur** est un utilisateur disposant d'un accès à la console d'administration de votre compte. Ce chapitre décrit comment ajouter, modifier, désactiver, supprimer un administrateur, et comment ajuster finement ses privilèges sur la plateforme.

![Page principale "Gestion des administrateurs"](img/01-liste-administrateurs.png)

La page **Gestion des administrateurs** liste tous les administrateurs créés sur votre compte. Chaque ligne indique le **nom**, le **prénom**, l'**adresse email** et la **date de dernière tentative de connexion**. Les filtres, dans le bloc **Filtres** à gauche du tableau, permettent de restreindre la liste par texte libre ou par privilège. Les boutons — **Créer un administrateur**, **Importer des administrateurs** et **Exporter vers Excel** — se trouvent dans le bloc **Actions**, au-dessus des filtres.

Accédez à cette page via le menu **Compte → Administrateurs**. L'entrée n'apparaît dans le menu que si vous êtes autorisé à gérer les autres administrateurs du compte.


## Types d'administrateurs {#types-d-administrateurs}

La plateforme distingue deux profils principaux pour les administrateurs d'un compte client :

- **Administrateur principal** — dispose de l'ensemble des droits sur le compte : il peut gérer tous les candidats, tous les groupes, modifier les paramètres du compte, et créer ou révoquer d'autres administrateurs. Il y a en général **un seul** administrateur principal par compte.
- **Administrateur de groupe** — accès restreint aux candidats et résultats des **groupes qu'il est chargé de gérer**, ainsi qu'aux groupes publics. Idéal pour déléguer la gestion d'une promotion, d'un service ou d'un client à un responsable local sans lui ouvrir tout le compte.

Le profil est choisi au moment de la création (voir [Ajouter un administrateur](#ajouter-un-administrateur)). Au-delà du profil, les **privilèges fins** (lecture/écriture/suppression sur les candidats, les modèles d'email, les sessions, etc.) sont réglables individuellement — voir [Modifier les privilèges](#modifier-les-privileges).


## Ajouter un administrateur {#ajouter-un-administrateur}

La création d'un administrateur se fait en **deux étapes** : choix du rôle, puis saisie des coordonnées.

### Étape 1 — Choix du rôle

1. Depuis la page **Gestion des administrateurs**, cliquez sur **Créer un administrateur**.

    ![Fenêtre de choix du rôle](img/02-modal-creation-role.png)

2. Dans la fenêtre qui s'ouvre, choisissez le **rôle** dans la liste déroulante (Administrateur principal, Administrateur de groupe, etc.).

3. Validez. La plateforme crée immédiatement un enregistrement vide et ouvre la fenêtre de saisie des coordonnées.

### Étape 2 — Coordonnées

![Fenêtre de saisie des coordonnées](img/03-modal-creation-form.png)

Remplissez les champs :

- **Civilité** — Monsieur / Madame.
- **Nom** — nom de famille.
- **Prénom** — prénom.
- **Adresse mail** — sert à la fois d'identifiant de connexion et d'adresse de notification. Doit être unique sur la plateforme.
- **Langue** — langue de l'interface pour cet administrateur. Les emails système (réinitialisation de mot de passe, etc.) sont aussi envoyés dans cette langue.
- **Commentaire** — note libre, facultative.

Cliquez sur **Enregistrer** pour valider la création. Le nouvel administrateur apparaît immédiatement dans le tableau.

> 💡 **Mot de passe initial** — Aucun mot de passe ne vous est demandé. L'administrateur le définira lui-même via le **lien de premier accès** envoyé à son adresse email. Voir [Envoyer les identifiants](#envoyer-les-identifiants) pour renvoyer ce lien si nécessaire.


> ⚠️ **Nombre maximal d'administrateurs** — Si votre pack limite le nombre d'administrateurs du compte, la création est refusée une fois cette limite atteinte, avec le message *« Vous avez atteint le nombre maximal d'administrateurs correspondant à votre pack actuel. »*


## Importer des administrateurs {#importer-des-administrateurs}

Pour créer plusieurs administrateurs en une fois, importez-les depuis un fichier. L'import se déroule en **trois temps** : choix du fichier, aperçu, puis envoi des invitations.

1. Sur la page **Gestion des administrateurs**, cliquez sur **Importer des administrateurs**. La fenêtre décrit le format attendu : une ligne par administrateur, avec les colonnes **lst_nam** (nom), **fst_nam** (prénom), **ema** (adresse mail), **gen_id** (civilité), **lan_id** (langue) et **rol_id** (rôle). Elle liste les codes acceptés pour les **civilités**, les **langues** et les **rôles** de votre compte ; le bouton **Télécharger le fichier modèle** fournit un fichier prêt à remplir.
2. Sélectionnez votre fichier (Excel ou CSV) dans **Fichier à importer**, puis cliquez sur **Importer**.
3. La page **Aperçu de l'import d'administrateurs** indique le sort de chaque ligne : **Prêt à importer**, **Ignoré** (un administrateur utilise déjà cette adresse mail) ou en erreur, avec le motif (civilité, langue ou rôle non valide, par exemple). Un fichier est limité à **1000 administrateurs** : les lignes suivantes ne sont pas lues. Rien n'est encore créé à ce stade.
4. Confirmez l'import. Un administrateur est créé, avec les privilèges de son rôle, pour chaque ligne prête ; la page de résultat indique le nombre d'administrateurs créés.
5. **Aucun email n'est envoyé pendant l'import.** Sur la page de résultat, cliquez sur **Envoyer l'email d'invitation aux administrateurs créés** : chaque nouvel administrateur reçoit son lien de connexion et son mot de passe temporaire. Si certains emails n'ont pas pu partir, la page l'indique et vous pouvez relancer l'envoi.

> 💡 **Adresse déjà utilisée ailleurs** — Si une adresse mail est déjà celle d'un administrateur d'un autre environnement, la ligne est en erreur : ajoutez cet administrateur avec le bouton **Créer un administrateur**.


## Modifier un administrateur {#modifier-un-administrateur}

1. Sur la page **Gestion des administrateurs**, repérez la ligne de l'administrateur à modifier.

    ![Boutons d'action en bout de ligne](img/06-row-actions.png)

2. Cliquez sur l'icône **Editer** (crayon) en bout de ligne. La fenêtre **Modifier un administrateur** s'ouvre.

    ![Fenêtre de modification](img/04-modal-modification.png)

3. Modifiez les champs souhaités (civilité, nom, prénom, adresse mail, langue d'interface, commentaire).

4. Cliquez sur **Enregistrer**. Les changements sont appliqués immédiatement.

> 💡 **Votre propre compte** — L'icône **Editer** n'apparaît pas sur votre propre ligne. Vos informations personnelles, votre langue d'interface, votre mot de passe et vos tokens d'accès à l'API se gèrent sur la page **Mon compte** (menu **Compte → Mon compte**) — voir [Mon compte](/ai/fr/account/#mon-compte).


## Modifier les privilèges {#modifier-les-privileges}

Les **privilèges** sont des droits fins (lecture, écriture, suppression) sur les différentes ressources de la plateforme : candidats, groupes, sessions, modèles d'email, etc. Vous pouvez les ajuster individuellement pour chaque administrateur, en plus du rôle choisi à la création.

### Procédure

1. Sur la page **Gestion des administrateurs**, repérez la ligne de l'administrateur. Cliquez sur l'icône **Privilèges** (silhouette avec coche) en bout de ligne.

    ![Fenêtre de modification des privilèges](img/05-modal-privileges.png)

2. La fenêtre **Gestion des privilèges** affiche les privilèges **par catégorie** : choisissez la catégorie dans la liste **Types de privilèges** pour afficher ses privilèges. Pour chaque privilège, une case à cocher indique si l'administrateur le possède. Un privilège requis par un autre privilège coché est coché automatiquement et ne peut pas être décoché. Vous ne pouvez accorder ou retirer que les privilèges **que vous possédez vous-même** : les autres sont grisés, avec l'infobulle *« Vous ne disposez pas de ce privilège : vous ne pouvez ni l'accorder ni le retirer. »*, et restent inchangés à l'enregistrement.

3. Cochez ou décochez les privilèges souhaités.

4. Cliquez sur **Enregistrer**. Les nouveaux privilèges sont actifs immédiatement.

### Lecture des privilèges

Chaque ressource expose en général trois niveaux :

- **Lecture** — l'administrateur peut consulter mais pas modifier.
- **Écriture** — l'administrateur peut créer et modifier.
- **Suppression** — l'administrateur peut supprimer des enregistrements.

Certains privilèges sont **transverses** ; par exemple *Lecture/écriture des emails d'un autre administrateur* permet à un administrateur de gérer les modèles d'email créés par ses collègues, et pas seulement les siens.

Deux privilèges concernent la [surveillance en direct](/ai/fr/proctoring/#surveillance-en-direct) : *Surveiller en direct les sessions de passage* rend l'administrateur sélectionnable comme surveillant d'une session et lui ouvre les pages de surveillance en direct ; *Voir toutes les sessions surveillées en direct* (qui exige le précédent) lui montre toutes les sessions du compte, et pas seulement celles dont il est surveillant.

> ⚠️ **Privilèges et rôle** — Les privilèges fins **s'ajoutent** au rôle, ils ne le remplacent pas. Un Administrateur principal a déjà tous les privilèges : l'icône **Privilèges** n'apparaît pas sur sa ligne. La fenêtre Privilèges sert surtout à **ouvrir** des accès supplémentaires à un Administrateur de groupe.

### Filtrer par privilège

Le filtre **Privilèges** du bloc **Filtres** (par défaut sur **Tous les privilèges**) permet d'isoler les administrateurs disposant d'un privilège donné. C'est utile pour, par exemple, identifier rapidement les administrateurs qui peuvent supprimer des candidats avant de revoir leurs droits.


## Désactiver et débloquer un administrateur {#desactiver-administrateur}

La désactivation **empêche un administrateur de se connecter**, sans supprimer son compte ni ses données. Il pourra être réactivé (« débloqué ») à tout moment.

### Désactiver

1. Sur la ligne de l'administrateur, cliquez sur l'icône **Désactiver** (cadenas fermé). La désactivation est immédiate, sans demande de confirmation, et la page se recharge.
2. L'icône **Désactiver** est remplacée par une icône **Débloquer** (cadenas ouvert), signalant que le compte est désormais bloqué.

### Débloquer

1. Sur la ligne d'un administrateur désactivé (ou verrouillé après plusieurs tentatives de connexion infructueuses), cliquez sur l'icône **Débloquer l'administrateur**.
2. L'administrateur peut à nouveau se connecter normalement.

> 💡 **Désactivation vs suppression** — Préférez la **désactivation** lorsque vous voulez retirer temporairement l'accès — par exemple, un collaborateur en congé prolongé. Réservez la **suppression** aux comptes créés par erreur ou aux départs définitifs : la suppression est irréversible et fait perdre l'historique d'événements rattachés à l'administrateur.

> ⚠️ **Vous ne pouvez pas vous désactiver vous-même** — Les boutons Désactiver et Débloquer n'apparaissent pas sur votre propre ligne. Pour transférer un compte, créez d'abord un nouvel administrateur principal, demandez-lui de se connecter au moins une fois, puis demandez-lui de désactiver votre ancien compte.


## Réinitialiser le 2FA {#reinitialiser-2fa}

Si l'authentification à deux facteurs (2FA) est activée sur le compte et qu'un administrateur a perdu l'accès à son application d'authentification, vous pouvez **réinitialiser son 2FA** pour qu'il le reconfigure à sa prochaine connexion.

1. Sur la ligne de l'administrateur, cliquez sur l'icône **Réinitialiser le 2FA** (icône clé). Une fenêtre vous demande de confirmer : *« Voulez-vous vraiment réinitialiser le 2FA de cet administrateur ? »* Validez ; un message confirme la réinitialisation.
2. À sa prochaine connexion, l'administrateur sera invité à re-scanner un QR code et à reconfigurer son application d'authentification.

> 💡 **Disponibilité** — L'icône **Réinitialiser le 2FA** n'apparaît que si l'authentification à deux facteurs est activée pour votre compte. Si vous ne la voyez pas, c'est que le compte ne l'utilise pas — il n'y a alors rien à réinitialiser.


## Envoyer les identifiants {#envoyer-les-identifiants}

Le bouton **Envoyer les identifiants** envoie à l'administrateur un email contenant un **lien de réinitialisation de mot de passe**. C'est l'action à utiliser dans deux cas :

- L'administrateur vient d'être créé et n'a pas encore reçu (ou a perdu) son lien de premier accès.
- L'administrateur ne se souvient plus de son mot de passe — plutôt que lui demander de cliquer sur « Mot de passe oublié » sur la page de connexion, vous pouvez lui pousser le lien depuis l'administration.

### Procédure

1. Sur la ligne de l'administrateur, cliquez sur l'icône **Envoyer les identifiants** (icône enveloppe).
2. La plateforme envoie immédiatement l'email — aucune confirmation supplémentaire n'est demandée.
3. Une notification de succès apparaît en haut à droite de l'écran.

> 💡 **Validité du lien** — Le lien de réinitialisation a une durée de vie limitée. Si l'administrateur ne l'utilise pas dans le délai imparti, renvoyez-en un nouveau via la même procédure.


## Supprimer un administrateur {#supprimer-un-administrateur}

1. Sur la ligne de l'administrateur, cliquez sur l'icône **Supprimer** (poubelle).
2. Une fenêtre de confirmation s'affiche.

    ![Confirmation de suppression](img/07-confirmation-suppression.png)

3. Validez. L'administrateur est supprimé immédiatement.

> ⚠️ **Suppression définitive** — Contrairement à la désactivation, la suppression est **irréversible**. Les éléments rattachés à cet administrateur ne sont pas perdus : ses groupes et ses modèles d'email **vous sont transférés**, et vous le remplacez comme destinataire des alertes crédit. Avant de supprimer, **préférez la [désactivation](#desactiver-administrateur)** si l'objectif est seulement de couper l'accès.

> 💡 **Vous ne pouvez pas vous supprimer vous-même** — Comme pour la désactivation, le bouton Supprimer n'apparaît pas sur votre propre ligne.


## Exporter la liste {#exporter-la-liste}

Le bouton **Exporter vers Excel** dans la barre d'actions génère un fichier `.xlsx` listant tous les administrateurs **filtrés à l'écran** au moment du clic. L'export inclut, en plus des colonnes visibles, la **liste détaillée des privilèges** de chaque administrateur — une vue très utile pour auditer périodiquement qui peut faire quoi sur votre compte.
