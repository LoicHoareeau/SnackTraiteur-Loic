# Spécifications fonctionnelles — Snack-traiteur de M. Payet

## Objectif et périmètre

Le site doit permettre de réserver un repas depuis un téléphone et de connaître la décision de M. Payet avant de se déplacer. Pour M. Payet, il doit faciliter le traitement des demandes pendant le pic de 10 h à 11 h. Le budget d’investissement est de 400 € et la première version est prévue sans abonnement.

Les besoins viennent du [cadrage](01-cadrage.md), du [compte rendu de l’entretien](02-compte-rendu.md) et du [parcours utilisateur](03-utilisateurs.md).

## Diagramme de cas d’utilisation

![Diagramme UML du site de réservation. Les acteurs sont le client, M. Payet et le service d’envoi d’e-mails. Le traitement d’une demande inclut la notification du client.](diagramme-cas-utilisation.svg)

Le client consulte le menu, réserve et suit sa demande sans compte. Une session authentifiée est requise pour gérer le menu et traiter les demandes. Toute décision de validation ou d’annulation déclenche un e-mail. Le retrait et le paiement se font au comptoir.

## Découpage des cas en user stories et critères d’acceptation

### CU01 — Consulter le menu du jour

**US01 — Accéder au menu et consulter les plats.** En tant que client, je veux ouvrir le menu du jour depuis le lien ou le QR code diffusé sur Instagram et Facebook afin de choisir mon repas.

- **Étant donné** qu’un menu a été publié, **quand** le client ouvre le lien ou scanne le QR code sur son téléphone, **alors** il accède sans connexion à un menu qui présente le nom, le prix, la photo, la description et les allergènes de chaque plat publié.
- **Étant donné** qu’un plat du menu est épuisé, **quand** le client consulte le menu, **alors** le plat reste visible avec la mention **Épuisé** et la réservation de ce plat est bloquée.

**US02 — Vérifier les horaires.** En tant que client, je veux distinguer les horaires de réservation et de retrait afin de savoir quand commander et quand venir.

- **Étant donné** que le service du midi est ouvert à la réservation, **quand** le client consulte le menu, **alors** il voit la plage de réservation de 9 h à 11 h et celle de retrait de 10 h à 14 h.
- **Étant donné** que le service du soir est proposé, **quand** le client consulte le menu, **alors** il voit la plage de réservation de 16 h à 19 h et celle de retrait de 18 h à 21 h.
- **Étant donné** que la plage de réservation en ligne est fermée, **quand** le client consulte le menu d’un service proposé, **alors** il peut voir les plats et le site lui indique quand passer au snack.

### CU02 — Demander une réservation

**US03 — Envoyer une demande sans compte.** En tant que client, je veux choisir un repas et transmettre mes coordonnées afin que M. Payet puisse traiter ma demande.

- **Étant donné** qu’un plat est disponible et que son service est ouvert à la réservation, **quand** le client saisit son nom, son prénom, son téléphone et une adresse e-mail valide, puis confirme le récapitulatif, **alors** une demande **En attente de validation** apparaît dans l’espace de gestion et le client obtient son lien personnel de suivi.
- **Étant donné** qu’un champ obligatoire est vide (nom, prénom, téléphone ou e-mail), **quand** le client envoie le formulaire, **alors** le champ est signalé et aucune demande n’est créée.
- **Étant donné** que l’adresse e-mail ne contient pas de `@`, **quand** le client envoie le formulaire, **alors** le champ à corriger est signalé et aucune demande n’est créée.
- **Étant donné** qu’un plat est passé à **Épuisé** après l’ouverture du formulaire, **quand** le client tente de réserver, **alors** le site signale la rupture et ne crée aucune demande pour ce plat.
- **Étant donné** qu’un plat est sélectionné, **quand** le client consulte le récapitulatif, **alors** il voit le plat, son prix, le service concerné et le paiement en espèces sur place. Aucune heure précise de retrait ne lui est demandée.

**Cas limites horaires.** **Étant donné** un plat disponible, un service proposé et un formulaire complet, **quand** le client envoie sa demande à l’heure indiquée à La Réunion, **alors** le site applique le résultat attendu à la réception de cette demande, même si le formulaire a été ouvert avant la fermeture.

| Service | Heure de réception | Résultat attendu |
|---|---|---|
| Midi | 8 h 59 | Demande bloquée et invitation à passer pendant les heures d’ouverture |
| Midi | 9 h 00 | Demande enregistrée, en attente de validation |
| Midi | 10 h 59 | Demande enregistrée, en attente de validation |
| Midi | 11 h 00 | Demande bloquée et invitation à passer pendant les heures d’ouverture |
| Soir | 15 h 59 | Demande bloquée et invitation à passer pendant les heures d’ouverture |
| Soir | 16 h 00 | Demande enregistrée, en attente de validation |
| Soir | 18 h 59 | Demande enregistrée, en attente de validation |
| Soir | 19 h 00 | Demande bloquée et invitation à passer pendant les heures d’ouverture |

### CU03 — Suivre sa réservation

**US04 — Retrouver le statut de sa demande.** En tant que client, je veux pouvoir rouvrir le lien de suivi afin de savoir si ma réservation est confirmée avant de me déplacer.

- **Étant donné** que le client dispose du lien personnel, **quand** il l’ouvre sans compte, **alors** il voit le statut courant de sa demande — **En attente de validation**, **Validée** ou **Annulée — repas épuisé**.
- **Étant donné** qu’une réservation est validée, **quand** le client consulte son suivi, **alors** le site indique les heures de retrait du service concerné et le paiement en espèces au comptoir.
- **Étant donné** qu’un visiteur ouvre le suivi sans lien valide, **quand** la page s’affiche, **alors** elle ne révèle aucune information sur une réservation.

**US15 — Effacer mes coordonnées après le service.** En tant que client, je veux que mes coordonnées soient supprimées à la fin du service pour qu’elles soient conservées uniquement le temps de gérer ma réservation.

- **Étant donné** que des demandes du midi et du soir contiennent des coordonnées, **quand** le service du midi se termine à 14 h, **alors** le site supprime les noms, prénoms, numéros de téléphone et adresses e-mail des demandes du midi. Les coordonnées transmises pour le service du soir restent disponibles jusqu’à la fin de ce service.
- **Étant donné** que des demandes du soir contiennent des coordonnées, **quand** le service du soir se termine à 21 h, **alors** le site supprime les noms, prénoms, numéros de téléphone et adresses e-mail des demandes du soir.

### CU04 — Notifier le client par e-mail

**US05 — Recevoir la décision de M. Payet.** En tant que client, je veux recevoir un e-mail lorsque ma demande est traitée afin de connaître la décision même après avoir fermé le site.

- **Étant donné** qu’une demande est en attente, **quand** M. Payet la valide, **alors** le site envoie un e-mail à l’adresse fournie avec la confirmation, les heures de retrait et le rappel du paiement en espèces.
- **Étant donné** qu’une demande est en attente, **quand** M. Payet l’annule parce que le plat est épuisé, **alors** le site envoie un e-mail indiquant l’annulation et son motif.
- **Étant donné** qu’une décision a déjà été enregistrée, **quand** la même action est soumise une seconde fois, **alors** le site ne déclenche pas un second e-mail pour cette décision.
- **Étant donné** qu’une décision est enregistrée et que l’envoi de l’e-mail est retardé, **quand** le client ouvre son lien de suivi, **alors** il voit la décision enregistrée.

### CU05 — Se connecter à l’espace de gestion

**US06 — Ouvrir un espace privé sur téléphone.** En tant que M. Payet, je veux me connecter afin de protéger les données des clients et l’accès à mon menu.

- **Étant donné** que M. Payet possède un compte de gestion, **quand** il se connecte avec des identifiants valides, **alors** il peut accéder aux demandes et aux fonctions de gestion du menu sur son téléphone.
- **Étant donné** qu’un visiteur n’est pas connecté, **quand** il tente d’afficher les demandes ou de modifier un plat, **alors** l’accès est refusé et aucune donnée client n’est affichée.

### CU06 — Gérer le menu et la disponibilité

**US07 — Publier et modifier une fiche repas.** En tant que M. Payet, je veux gérer les plats du jour afin que le menu affiche les repas que je propose.

- **Étant donné** que M. Payet est connecté, **quand** il publie une fiche avec le nom, le prix, la photo, la description et l’information sur les allergènes pour le service concerné, **alors** la fiche apparaît dans le menu de ce service.
- **Étant donné** qu’une fiche est publiée, **quand** M. Payet enregistre une modification, **alors** la fiche publique affiche les informations mises à jour.

**US08 — Marquer un plat comme épuisé.** En tant que M. Payet, je veux signaler une rupture depuis mon téléphone afin d’arrêter de recevoir des demandes pour ce plat.

- **Étant donné** qu’un plat est disponible, **quand** M. Payet le marque **Épuisé**, **alors** le statut est visible sur le menu, les nouvelles réservations sont bloquées et les demandes déjà en attente restent consultables pour être traitées.

**US14 — Ouvrir ou fermer les réservations du soir.** En tant que M. Payet, je veux pouvoir ouvrir ou fermer les réservations du soir afin d’adapter le service sur le site à l’ouverture du snack.

- **Étant donné** qu’il est 17 h, qu’au moins un plat est disponible et que les réservations du soir sont fermées, **quand** M. Payet les ouvre, **alors** le menu public permet de réserver les plats disponibles pour ce service.
- **Étant donné** qu’il est 17 h et que le service du soir accepte des réservations, **quand** M. Payet ferme les réservations du soir, **alors** le menu indique que la réservation en ligne est fermée et aucune nouvelle demande pour ce service n’est acceptée.
- **Étant donné** que les réservations du soir sont ouvertes, **quand** le client envoie une demande à 19 h pile, **alors** elle est bloquée conformément à la plage de réservation.

**US13 — Dupliquer une fiche repas.** En tant que M. Payet, je veux repartir d’une fiche existante afin d’éviter de saisir plusieurs fois les informations d’un plat récurrent.

- **Étant donné** qu’une fiche existe, **quand** M. Payet la duplique, **alors** il peut modifier la copie avant de la publier et la fiche d’origine reste disponible.

### CU07 — Consulter les demandes

**US09 — Voir les demandes en attente.** En tant que M. Payet, je veux voir les nouvelles demandes depuis mon téléphone afin de les traiter pendant le service.

- **Étant donné** qu’un client a envoyé une demande, **quand** M. Payet ouvre ou actualise la liste, **alors** il voit la demande en attente avec le plat, le service, l’heure d’envoi et les coordonnées fournies.

**US12 — Filtrer la liste des demandes.** En tant que M. Payet, je veux filtrer les demandes par service et par statut afin de retrouver rapidement celles à traiter.

- **Étant donné** que la liste contient des demandes de plusieurs services et statuts, **quand** M. Payet filtre les demandes du midi en attente, **alors** seules les demandes correspondant aux deux filtres sont affichées.

### CU08 — Traiter une demande

**US10 — Valider une demande.** En tant que M. Payet, je veux accepter une demande pour un repas disponible afin de confirmer son retrait au client.

- **Étant donné** qu’une demande est en attente et que le plat est disponible, **quand** M. Payet valide la demande, **alors** le statut passe à **Validée** dans l’espace de gestion et sur la page de suivi, et l’e-mail de confirmation est déclenché.
- **Étant donné** qu’une demande est en attente mais que son plat est marqué **Épuisé**, **quand** M. Payet tente de la valider, **alors** la validation est bloquée et la demande reste en attente jusqu’à ce qu’il l’annule.

Pour l’essai en service, la règle **RG04** est vérifiée au comptoir. Après validation, M. Payet sépare la portion réservée des portions encore disponibles à la vente.

**US11 — Annuler une demande pour un repas épuisé.** En tant que M. Payet, je veux annuler une demande encore en attente lorsque le repas est épuisé afin que le client sache qu’il ne doit pas se déplacer pour cette réservation.

- **Étant donné** que le plat est épuisé et qu’une demande reste en attente, **quand** M. Payet l’annule, **alors** son statut devient **Annulée — repas épuisé** et l’e-mail d’annulation est déclenché.

## Backlog MoSCoW

Le backlog est ordonné pour le périmètre proposé. Le Product Owner en tient l’ordre et arbitre les priorités avec les parties prenantes. **Spécifiée** signifie que les critères d’acceptation sont rédigés.

**Must** désigne les fonctions indispensables au MVP, **Should** les fonctions importantes qui peuvent attendre, **Could** les compléments facultatifs et **Won’t** les éléments écartés pour cette version.

| Ordre | Élément | Priorité | État |
|---|---|---|---|
| 1 | US01 — Accéder au menu et consulter les plats | Must | Spécifiée |
| 2 | US02 — Vérifier les horaires | Must | Spécifiée |
| 3 | US03 — Envoyer une demande sans compte | Must | Spécifiée |
| 4 | US06 — Ouvrir un espace privé sur téléphone | Must | Spécifiée |
| 5 | US07 — Publier et modifier une fiche repas | Must | Spécifiée |
| 6 | US08 — Marquer un plat comme épuisé | Must | Spécifiée |
| 7 | US14 — Ouvrir ou fermer les réservations du soir | Must | Spécifiée |
| 8 | US09 — Voir les demandes en attente | Must | Spécifiée |
| 9 | US10 — Valider une demande | Must | Spécifiée |
| 10 | US11 — Annuler une demande pour un repas épuisé | Must | Spécifiée |
| 11 | US05 — Recevoir la décision par e-mail | Must | Spécifiée |
| 12 | US04 — Retrouver le statut de sa demande | Must | Spécifiée |
| 13 | US15 — Effacer les coordonnées à la fin du service | Must | Spécifiée |
| 14 | US12 — Filtrer par service et par statut | Should | Proposée |
| 15 | US13 — Dupliquer une fiche repas | Could | Proposée |
| 16 | Paiement en ligne et livraison | Won’t | Hors périmètre de la première version |
| 17 | SMS et notifications push | Won’t | Hors périmètre de la première version |
| 18 | Compteur automatique de portions | Won’t | Hors périmètre de la première version |

## Story map

Les colonnes suivent le parcours client, avec les tâches de gestion associées à chaque activité. La ligne de coupe sépare le MVP des améliorations proposées.

| Version | Découvrir et choisir | Réserver | Traiter la demande | Suivre, retirer et payer |
|---|---|---|---|---|
| **MVP · Parcours client** | US01 Menu et plats · US02 Horaires | US03 Formulaire et récapitulatif | — | US04 Page de suivi · US05 E-mail de décision · US15 Effacement des coordonnées |
| **MVP · Gestion du snack** | US06 Connexion · US07 Fiches repas · US08 Ruptures | US14 Ouverture et fermeture des réservations du soir | US09 Demandes en attente · US10 Validation · US11 Annulation | — |
| **Ligne de coupe MVP** | — | — | — | — |
| **Après le MVP** | US13 Dupliquer une fiche · Could | — | US12 Filtrer les demandes · Should | — |

## Règles de gestion

| ID | Règle | User stories associées |
|---|---|---|
| RG01 | Les horaires sont ceux de La Réunion. Les réservations du midi commencent à 9 h et ferment à 11 h pile. Les réservations du soir commencent au plus tôt à 16 h et ferment à 19 h pile. Le retrait se fait de 10 h à 14 h le midi et de 18 h à 21 h lorsque le service du soir est proposé. | US02, US03, US04, US05 |
| RG02 | Le menu reste consultable lorsque les réservations en ligne sont fermées. En dehors des plages, le client doit venir sur place pendant les heures d’ouverture. Le site vérifie la plage, l’ouverture du service et la disponibilité du plat à la réception de chaque demande. | US02, US03, US14 |
| RG03 | Le client réserve sans compte. Le nom, le prénom, le téléphone et l’e-mail sont obligatoires. L’e-mail communique la décision. Le téléphone sert aux échanges ponctuels liés à une commande ou à un problème, que le snack appelle le client ou que le client appelle le snack. Le lien individuel donne accès au suivi de la demande concernée. Les coordonnées saisies sont accessibles dans l’espace privé de gestion jusqu’à leur suppression selon RG10. | US03, US04, US05, US06, US09, US15 |
| RG04 | Une demande débute **En attente de validation**. M. Payet peut la faire passer à **Validée** si le plat est disponible ou à **Annulée — repas épuisé** si le plat est épuisé. Dès qu’il valide une demande, il met la portion de côté pour la remettre au client. | US03, US04, US10, US11 |
| RG05 | Une décision déclenche un seul e-mail de validation ou d’annulation. Le statut de la réservation dépend de la décision enregistrée par M. Payet. La page de suivi reste consultable en cas de retard de l’e-mail. | US04, US05 |
| RG06 | M. Payet signale manuellement qu’un plat est épuisé. Le plat reste visible et les nouvelles demandes sont bloquées. Les demandes déjà en attente restent visibles pour qu’il puisse les annuler individuellement. Les 200 repas du midi décrivent le volume du service. | US01, US03, US08, US11 |
| RG07 | Le retrait se fait après validation, sans rendez-vous individuel, pendant les heures d’ouverture du service concerné. Le règlement se fait en espèces au comptoir. | US03, US04, US05 |
| RG08 | Le client peut consulter les allergènes du plat avant d’envoyer sa demande. Seul un utilisateur autorisé peut accéder aux coordonnées des clients, modifier le menu ou traiter les demandes. | US01, US06, US07, US09, US10, US11 |
| RG09 | Le projet part du principe que le snack assure un service le midi et le soir. M. Payet décide quand ouvrir ou fermer les réservations du soir depuis son espace de gestion, dans la plage définie en RG01. | US14 |
| RG10 | Le site supprime automatiquement le nom, le prénom, le téléphone et l’e-mail des demandes à la fin du service concerné, à 14 h pour le midi et à 21 h pour le soir, heure de La Réunion. La règle s’applique à chaque demande, quel que soit son statut. | US15 |
