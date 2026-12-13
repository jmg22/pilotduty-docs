# Règles de rédaction

Ces textes sont publics. Ils doivent décrire **ce que les produits font vraiment**.

## Véracité

- N'écrire que des fonctions publiées. Source : les inventaires `FEATURES_PilotDuty_iOS` et `FEATURES_PilotDuty_Manager` (Linear, TOT-419).
- Respecter les sections « À ne pas présenter comme disponible » des inventaires. En particulier, ne jamais écrire :
  - que la maintenance bloque une réservation, ou qu'une alerte d'échéance est envoyée (médical, compétences, inspections) ;
  - que les forfaits prépayés comptent des heures (c'est un crédit en argent) ;
  - que la Boutique du Manager vend en ligne (comptoir seulement, sur activation) ;
  - que les mémos partent par SMS (courriel et notification seulement) ;
  - qu'une signature électronique est « conforme », « certifiée » ou « approuvée » par une autorité ;
  - qu'il existe un essai gratuit, PayPal ou un « support prioritaire ». Le « premier membre gratuit » du Manager et le rabais de l'organisation par membre abonné à l'app sont permis depuis le 1er décembre 2026 (décision de JMG) ;
  - que l'app permet de réserver (elle n'a aucune fonction de réservation) ;
  - Google Agenda par connexion (seuls les liens iCal sont acceptés), la connexion par lien ou par SMS, la double authentification.
- Exception confirmée par JMG : la confirmation « safe » du suivi de vol est active.
- Décision de JMG (TOT-419, 2026-11-01) : les cartes d'embarquement Apple Wallet et Google Wallet se présentent toutes les deux.
  Le courriel de confirmation de production montre les deux boutons ; Google Wallet n'y a pas encore été essayé sur un
  téléphone Android (essai recommandé). Le code QR de la carte ouvre la réservation dans le Manager pour un membre connecté :
  pas d'écran de scan ni d'enregistrement dédié.
- Numérisation du carnet papier : comprise dans PilotDuty+ (décision JMG).
- Paliers de l'app (décision JMG, décembre 2026) : Gratuit sans limite de vols, avec l'enregistrement par GPS, le démarrage du suivi par balise iBeacon et la liste des vols du carnet ; totaux, rapports et carte des trajets dans PilotDuty+, et compris pour les membres d'une organisation abonnée au Manager. Ne plus écrire de limite de 3 vols par mois, ni qu'un abonnement est demandé pour la balise.
- Balise iBeacon (précision de JMG, 2026-12-02) : la balise détecte seulement la proximité de l'avion ; le suivi GPS démarre alors et détecte les phases du vol. Ne jamais écrire que l'app enregistre « par GPS ou par balise ».
- Détection d'un vol (JMG, 2026-12-04) : le suivi d'un vol démarre seulement par la balise iBeacon de l'avion ou par une recharge configurée (iPad à bord qui charge au démarrage de l'avion), les deux réglées dans la fiche de l'avion et offertes dans la version gratuite. Les zones GPS servent au temps de service (travail, repos), jamais à détecter un vol. Ne jamais écrire qu'un aérodrome ou une « zone » démarre le suivi d'un vol.
- Temps de service (JMG, 2026-12-04) : le Manager et l'app font le même calcul réglementaire (bibliothèque duty-core) : RAC 702 et 703 à 705, FAA Part 135 (sous-partie F) et Part 117, EASA (sous-parties FTL et Q), avec rapports PDF pour les autorités. Ne plus écrire « repères indicatifs » ni « repères ». Ce n'est plus une bêta : ne jamais écrire « bêta », ni le réglage « Duty (Beta) » (il s'appelle « Duty ») (JMG, 4 décembre 2026). Les absences ne se bloquent pas d'elles-mêmes au calendrier.
- Mode zombie (JMG, 2026-12-04) : en production, offert à tous. Un vol est détecté et reconstruit en brouillon, avec des heures estimées, même quand l'app a été fermée de force. Le score de confiance multi-sources (GPS, estimation mouvement + GPS, ADS-B pour les abonnés Pro) aussi.
- Étapes du vol (JMG, 2026-12-04) : « départ, décollage, atterrissage, arrivée », jamais « hors cales / sur cales » ; « temps de vol » = flight time, « temps dans les airs » = air time.
- Un point incertain ne s'écrit pas : il va dans les questions pour JMG.

## Vocabulaire

- **Organisation** est le mot général. « École de pilotage » (« flight school ») est permis seulement dans la liste des types d'organisations (location d'avions, taxi aérien et nolisement, travail aérien, vols touristiques, aéroclubs, groupes de propriétaires, écoles de pilotage), jamais seul : PilotDuty n'est pas un produit pour les écoles seulement (JMG, 4 décembre 2026).
- L'app et le Manager partagent la même base : écrire « même base », « remonte », jamais « synchronisation ».
- Forfaits pilote : Gratuit, PilotDuty+, PilotDuty Pro (App Store). Abonnement d'organisation au Manager (Stripe) : prix selon le nombre de membres, par membre jusqu'à 25 membres (le premier gratuit), puis paliers à prix fixe, sur mesure au-delà ; rabais par membre abonné à l'app ; prix affilié de l'app pour les membres d'une organisation qui paie au moins une place. Les forfaits « Growth » et « Unlimited » n'existent plus : ne plus les nommer (JMG, 4 décembre 2026). Les deux familles restent distinctes.
- Prix : en dollars américains, seulement sur la page Tarifs du site.
- Slogan « Because Time Matters » : toujours en anglais.

## Citation par les moteurs de recherche et les IA

Décision de JMG du 4 décembre 2026 (audit SEO et IA). Les réponses de la FAQ et le début des guides sont repris tels quels par Google et par les assistants (ChatGPT, Claude, Perplexity, Gemini). Le site les publie aussi dans `/llms.txt` et `/llms-full.txt`.

- Une réponse de la FAQ tient seule : sa première phrase répond à la question et nomme le sujet (« PilotDuty Manager est… », pas « C'est… » ni « Oui pour… »).
- Écrire « l'app PilotDuty » ou « PilotDuty Manager » plutôt que « l'app » seul quand la phrase peut être citée hors de la page.
- Un chiffre, un prix ou un règlement s'écrit en entier (« RAC 702 et 703 à 705 »), sans renvoyer à une autre page pour l'essentiel.

## Style

- Phrases courtes, voix active, « vous ».
- Un fichier = une tâche ou un sujet. Commencer par ce que la fonction permet de faire.
- Libellés de l'interface entre guillemets français « … » (en anglais : “…”).
- En-tête YAML écrit à la main : mettre `title`, `description` et `question` entre guillemets doubles (« : » casse le YAML). Keystatic met lui-même les guillemets nécessaires.
- Pas de JSX ni de HTML dans les fichiers : Markdown simple. Éviter les caractères `{`, `}`, `<` et `>` dans le texte (ils ont un sens en MDX).

## Images

- Une image appartient à une page : `media/<langue>/<section>/<nom-du-fichier-de-la-page>/<image>.png`,
  par exemple `media/fr/app/carnet-de-vol/logbook-summary.png`. Les versions française et anglaise ont chacune leur copie.
  Cette organisation est celle de l'éditeur Keystatic du site : il n'affiche et ne garde que les images rangées ainsi.
- Dans le texte : `![Texte alternatif descriptif](/docs-media/fr/app/carnet-de-vol/logbook-summary.png)`, sur sa propre ligne,
  après l'étape illustrée. Le site sert `media/` à l'adresse `/docs-media/`.
- Noms d'images en anglais, en minuscules et tirets. Texte alternatif dans la langue de la page. Les captures montrent l'interface en anglais.
- Pas de données personnelles réelles (numéro, courriel, nom, visage, photo de document) : floutez-les.
- Avec Keystatic (`/keystatic` sur le site), le bouton d'image du texte range le fichier au bon endroit.

### Images du site (accueil, pages App et Manager, boutique)

- Une fiche par image, dans Keystatic (menus « Site · … ») : `site/images/<fiche>.yaml`, fichiers dans `media/site/<fiche>/`.
  Liste des 34 fiches et de leurs endroits : `CAPTURES.md` du dépôt `pilotduty-site`.
- Le plus simple : sur le site, connecté à Keystatic, cliquer le crayon de l'image. Le site se republie en 2 à 3 minutes.
- Une fiche vide garde l'image par défaut. Pour revenir à l'image par défaut, vider le champ et enregistrer.
- Captures : données de démonstration seulement ; barre d'état avec réseau, Wi-Fi et batterie pleins (règles d'Apple).
- Badges d'Apple et de Google (App Store, iBeacon, Apple Wallet, Google Wallet) : fichiers officiels seulement, jamais modifiés.
