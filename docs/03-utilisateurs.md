# Utilisateurs — Snack-traiteur de M. Payet

## Personas

Le profil de M. Payet s’appuie sur l’entretien. Les deux profils clients sont des hypothèses à valider auprès de la clientèle du snack.

| Persona | Situation | Objectif | Besoin pour la maquette |
|---|---|---|---|
| Client pressé du midi | Consulte le menu sur son téléphone avant ou pendant sa pause. | Réserver rapidement et savoir si son repas est confirmé avant de se déplacer. | Voir les plats disponibles, les prix et l’heure limite de réservation dès le menu. Recevoir la décision par e-mail. |
| Client qui découvre le snack | Arrive depuis Instagram ou Facebook et cherche un repas à emporter. | Comprendre ce qui est proposé et comment retirer son repas. | Comparer les plats, consulter leurs photos et allergènes, puis retrouver les horaires et le paiement en espèces. |
| M. Payet, gérant | Accueille les clients et répond aux appels pendant le pic de 10 h à 11 h. | Traiter les réservations sur son téléphone tout en poursuivant le service. | Consulter les demandes en attente, valider ou annuler une demande et marquer un plat comme épuisé depuis son espace privé. |

## Carte d’empathie — Le client pressé du midi

Les éléments ci-dessous décrivent des comportements et attentes à vérifier auprès des clients du snack.

| Dit | Pense | Fait | Ressent |
|---|---|---|---|
| Demande quels plats sont encore disponibles et à quel prix. | Veut savoir si le repas lui est réservé avant de partir. | Consulte le menu sur son téléphone, choisit un plat, réserve puis vérifie la décision dans sa messagerie ou sur la page de suivi. | Peut hésiter à se déplacer pendant l’attente. Une confirmation qui indique quand passer le rassure. |

## Parcours du client

| Étape | Action du client | Ce que montre la maquette |
|---|---|---|
| Accéder au menu | Ouvre le lien ou scanne le QR code diffusé sur Instagram ou Facebook. | Menu du jour, horaires du snack et plages de réservation en ligne. |
| Choisir un repas | Compare les plats, leurs prix, leurs photos et leurs allergènes. | Les plats épuisés restent visibles avec la mention **Épuisé**. Leur bouton de réservation est désactivé. |
| Envoyer une demande | Choisit un plat et renseigne son nom, son prénom, son téléphone et son e-mail. | Récapitulatif de la demande, prix et mention **Paiement en espèces sur place**. |
| Consulter la décision | Attend la décision de M. Payet. | La page indique **En attente de validation** dès l’envoi. Un e-mail communique ensuite **Réservation validée** ou **Réservation annulée — repas épuisé**. La page de suivi reste accessible sans compte. |
| Retirer le repas | Après validation, vient au snack pendant les heures d’ouverture du service concerné et paie en espèces. | La confirmation rappelle les horaires de retrait. Le client vient sans réserver d’heure précise. |

Si la réservation en ligne est fermée, le menu indique la prochaine plage de réservation ou invite le client à passer au snack pendant les heures d’ouverture.

## Benchmark

Le comparatif s’appuie sur les fonctionnalités et les tarifs publiés par les services. Les parcours de commande n’ont pas été testés.

### Références à La Réunion

| Référence | Ce que le service présente | Application au projet |
|---|---|---|
| **BarkètPlace** | Annuaire réunionnais avec plats du jour, prix, disponibilité, horaires et moyens de paiement. La commande en ligne, le paiement intégré et la livraison figurent dans une phase future. [Présentation et feuille de route](https://www.barketplace.re/application) · [FAQ](https://www.barketplace.re/contact) | Afficher ensemble le prix, les horaires et la disponibilité. Garder les plats épuisés dans le menu avec une mention visible. |
| **La Fée Maison — Saint-Pierre** | Menu interactif, commande à emporter et confirmation avec une estimation du temps de préparation. [Commande à emporter](https://www.lafeemaison974.com/livraison-de-nourriture-a-emporter) | Donner un accès direct au menu du snack et montrer clairement que le client attend la validation avant de se déplacer. |
| **deliv.food — Le Port** | Menu du jour pour les salariés, commande avant 10 h, paiement en ligne et livraison au bureau à midi. [Fonctionnement](https://www.deliv.food/) · [Menu](https://www.deliv.food/shop) | Afficher l’heure limite dès le menu, par exemple **Réservations du midi jusqu’à 11 h**. |
| **Kashéo** | Validation par le commerçant, code de retrait et paiement au comptoir. Le client choisit une heure de retrait. L’offre à l’usage affiche 0,50 € HT par commande retirée. [Click & Collect Kashéo](https://kasheo.app/fr/solutions/click-and-collect-reunion) | Annoncer le paiement au retrait dès le récapitulatif et rappeler les heures d’ouverture dans la confirmation. |
| **Safarfood** | Plateforme réunionnaise proposant la livraison, le retrait ou la commande sur place selon l’établissement. Suivi de commande et alertes annoncées par e-mail, SMS ou notification. [Parcours et services](https://www.safarfood.com/) | Rendre lisibles les trois statuts du snack — **En attente**, **Validée** et **Annulée — repas épuisé**. |

### Autres solutions

| Référence | Ce que le service présente | Adéquation au projet |
|---|---|---|
| **GloriaFood** | Offre de base gratuite, menu mobile et confirmation de commande. [Offres et tarifs](https://www.gloriafood.com/pricing) | À vérifier avec le budget de 400 €. Tester les deux plages de réservation et le maintien des plats épuisés à l’écran. |
| **Clickeat** | Réception sur téléphone, paiement au retrait et gestion des ruptures. Le forfait de 59 € HT par mois implique un engagement d’un an, soit 708 € HT. [Fonctionnalités](https://www.click-eat.fr/commande-en-ligne) · [Tarifs](https://www.click-eat.fr/tarifs) | Les fonctions sont proches du besoin. Le coût de l’engagement dépasse le budget de 400 €. |
| **Flipdish** | Site de commande avec gestion du menu et parcours de retrait. L’offre web démarre à 588 € par an en facturation annuelle. [Parcours de retrait](https://help.flipdish.com/en/articles/9585671-delivery-and-collection-order-flow-for-online-orders) · [Tarifs](https://www.flipdish.com/pricing-online-ordering) | Le parcours de retrait fournit un point de comparaison. Le prix de l’offre annuelle dépasse le budget. |

Pour la maquette, BarkètPlace sert de référence pour la présentation du menu, La Fée Maison pour la réservation auprès d’un seul restaurant et deliv.food pour l’affichage de l’heure limite de commande. Les situations à tester sont une demande validée, une demande annulée faute de portion et une tentative de réservation après 11 h.
