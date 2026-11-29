# Architecture générale du GitHub
 - Les fichiers a l'extérieur sont la pour être transférés entre les différents ordinateurs
 - le fichier "A faire" est une liste de suggestion pour améliorer le site. Il a servi au cour de l'année entre nous mais nous permet aussi de vous communiquer les problèmes que nous n'avons pas pu résoudre.
 - Le site lui-même tient en trois fichiers : index.html , app.js, style.css

# Les fichiers du site

## index.html – Structure et contenu statique

Ce fichier contient l’ossature générale du site.
Il s’agit du fichier qui décrit la structure et les éléments visibles du site.
Il définit :
 - la structure des pages (header, navigation, footer, zone de contenu),
 - les différents écrans statiques (Accueil, À propos, Contact, etc.),
 - les emplacements où seront injectés les contenus dynamiques,
 - les liens internes de navigation via les ancres #/….

 -Lignes 1–2 — Déclaration du document : HTML5 et langue française,<br>
 -Lignes 5–13 — <head> : informations invisibles : encodage (6), adaptation mobile (7), titre de l'onglet (8), description (9), icône (10), feuille de style style.css?v= (11), bibliothèque PapaParse (12),<br>
 -Ligne 16 — <body id="top"> : l'identifiant top est la cible du lien « Retour haut ».<br>
 -Lignes 17–107 — <header> : en-tête visible sur toutes les pages.<br>
 -Ligne 18 — .wrap : conteneur qui centre le contenu de l'en-tête.<br>
 -Lignes 19–23 — Logo .brand : image et nom, lien vers l'accueil (#/).<br>
 -Lignes 25–31 — Menu nav.topnav : liens vers les pages (#/…). data-nav sert à surligner la page active, data-i18n donne la clé de traduction.<br>
 -Ligne 34 — .spacer : espace flexible qui pousse la barre d'outils à droite.<br>
 -Lignes 37–105 — .toolbar : barre d'outils : langue et accessibilité.<br>
 -Lignes 38–44 — Sélecteur de langue #lang : Français / English, lu par app.js.<br>
 -Lignes 46–105 — Menu d'accessibilité : bouton #accessibilityToggle (47–50) et panneau #accessibilityPanel (51–105).<br>
 -Lignes 53–63 — Réglage « taille du texte » : menu #font (56–60 : A, A+, A++) et bouton #resetAccessibility (61) qui remet tout par défaut.<br>
 -Lignes 65–71 — Réglage « mode nuit » : bouton #themeToggle (67–70).<br>
 -Lignes 73–101 — Lecture vocale : boutons « lire la sélection » #speakSelection (76), « lire la page » #speakPage (78), « stop » #stopSpeech (80) ; choix de la voix #speechVoice (85) ; vitesse .speech-rate (93–97) ; message d'état #speechStatus (101).<br>
 -Lignes 110–112 — <main> : contient #page, la zone vide remplie par app.js.<br>
 -Lignes 115–145 — <footer> : deux colonnes : « Ressources » (titre ligne 119 : mentions légales, confidentialité) et « Plan du site » (titre ligne 136).<br>
 -Ligne 148 — Bandeau du bas : mention © 2026 LibTech — Université de Bordeaux.<br>
 -Ligne 151 — Lien « Retour haut » : .footer-top-link, bouton flottant affiché après défilement.<br>
 -Lignes 156–174 — Template view-home : accueil : zone d'illustration (158), bloc de description .home-description (161), formulaire #homeSearchForm avec le champ #homeSearchInput (166–167).<br>
 -Lignes 177–227 — Template view-contact : page Contact : formulaire #contactForm (187), menu « sujet » (200).<br>
 -Lignes 230–265 — Template view-submit : page Soumettre : formulaire #soumettreForm (240), fenêtre de remerciement #soumettreModal (258).<br>
 -Lignes 268–314 — Template view-about : À propos : mission, vision, équipe et collaboration, équipe actuelle (promotion 2026–2027), encadrement, équipes précédentes.<br>
 -Lignes 317–325 — Template view-site-map : plan du site.<br>
 -Lignes 328–355 — Template view-legal : mentions légales.<br>
 -Lignes 358–394 — Template view-privacy : politiques de confidentialité.<br>
 -Ligne 395 — <script src="app.js?v=…"> : charge la logique du site, en dernier pour que la page existe déjà.<br>


## style.css – Mise en forme et présentation

Ce fichier regroupe l’ensemble des règles de style.
Il s’agit du fichier responsable de l’apparence visuelle du site.
Il contrôle notamment :
 - la disposition des blocs,
 - les couleurs, marges, polices et tailles,
 - l’aspect du header, du footer, des cartes et des fiches détaillées,
 - l’adaptation de l’interface aux écrans mobiles ou larges.
 - tout ce qui est "pour faire beau" en gros

 - Lignes 4–40 — Variables : :root (4–28) : couleurs (--bg, --panel, --ink, --muted, --accent, --border), ombre, largeur maximale, hauteur d'en-tête, largeur du panneau de filtres (--sidebar), arrondis, tailles de texte (--fs, --fs-sm). html[data-theme="dark"] (30–40) : les mêmes variables en mode nuit.<br>
 -Lignes 42–79 — Base : réinitialisation, html / body, liens, images, champs de formulaire.<br>
 -Lignes 81–101 — Boutons génériques : .btn et son survol.<br>
 -Lignes 103–135 — En-tête : header (106), header.accessibility-open (119), conteneur .wrap (125).<br>
 -Lignes 137–150 — Logo : .brand.<br>
 -Lignes 152–181 — Menu : nav.topnav, .navlink (162), page active (171), .spacer (178).<br>
 -Lignes 183–301 — Barre d'outils : .toolbar (186), .select (193), menu de langue (204–241), bouton Accessibilité (243–301).<br>
 -Lignes 303–415 — Panneau d'accessibilité : .accessibility-panel (303), réglages (340–401), message d'état (402), version nuit (410).<br>
 -Lignes 416–503 — Panneau : écrans : @media (min-width: 701px) (416) et (max-width: 700px) (463).<br>
 -Lignes 505–533 — Conteneurs de page : main (508), .page (513), .page.article > .section (521), #page.catalog-page (527).<br>
 -Lignes 534–590 — Catalogue : structure : .catalog-view (534), .catalog-search (543), .repo-layout (549), .sidebar (564), body.catalog-active (573).<br>
 -Lignes 590–672 — Titres de filtres : .sidebar-heading (590), .filters-toggle (606), flèches (616–631), .facet-heading (639–666).<br>
 -Lignes 673–753 — Filtres : .facet (674), cases .opt (685–711), .facet-select-all (713–739), .facet-reset (741), survol (749).<br>
 -Lignes 755–889 — Cartes : .grid (758), .card (771), survol (810), titre (816), description (822), lien .card-more (840–859), image .card-thumb (861–889).<br>
 -Lignes 891–910 — Pagination : .pagination.<br>
 -Lignes 912–945 — Pages de texte : .article (915), .hero (923), .meta (937), .section (942).<br>
 -Lignes 947–1033 — Formulaire de contact : règles .contact-*.<br>
 -Lignes 1035–1111 — À propos et mentions : .about-* (1035–1103) et .legal-card (1104).<br>
 -Lignes 1113–1132 — Pages de texte : mobile : @media (max-width: 700px).<br>
 -Lignes 1134–1305 — Fiche détaillée : .detail-* : bouton retour (1142), titre (1172), faits (1181–1207), description (1224–1240), image (1242–1277), métadonnées (1279–1305).<br>
 -Lignes 1307–1332 — Fiche : écrans : @media ≤ 900 px (1307) et ≤ 700 px (1317).<br>
 -Lignes 1334–1471 — Accueil : body.home #page (1334), .home-hero (1346), fond .home-background (1368), recherche .home-search et .catalog-search (1390–1431), .home-description (1432–1447, fond var(--panel)), mobile (1449).<br>
 -Lignes 1473–1505 — Anciennes règles de filtres : .filters-toggle (1476), disposition avec ou sans filtres (1496–1505).<br>
 -Lignes 1507–1607 — Pied de page : .footer (1510), colonnes (1523–1562), bouton retour haut (1564–1599), bandeau du bas (1601).<br>
 -Lignes 1609–1657 — Fenêtre de remerciement : .modal.<br>
 -Lignes 1659–1755 — Formulaire Soumettre : #soumettreForm (1662–1730) et .submit-page (1732–1755).<br>
 -Lignes 1757–1817 — Mode nuit : corrections : règles html[data-theme="dark"] propres à certains éléments.<br>
 -Lignes 1819–1830 — .sr-only : masque un texte à l'écran en le laissant lisible par les lecteurs d'écran.<br>
 -Lignes 1832–1947 — Réglages du catalogue : body.catalog-active : recherche (1832–1854), bouton de filtres (1856–1913), filtres (1915–1934), survol et focus (1935–1947).<br>
 -Lignes 1949–2005 — Adaptation aux écrans : ≤ 960 px (1949), ≤ 640 px (1966), ≤ 420 px (1984), ≥ 1450 px (1991), ≥ 1800 px (1998).<br>

## app.js – Fonctions et logique du site "en temps réel"

Ce fichier contient la logique de fonctionnement du site.
Il s’agit du fichier qui exécute la récupération des données et toute la partie dynamique.
Il assure :
 - le chargement et l’analyse du fichier CSV issu de Google Sheets,
 - l’interprétation des colonnes et la création des filtres,
 - la génération dynamique de l'affichages des techs (appelé "cards" dans le code)(facile a retenir : ça ressemble a des cartes visuellement) et des fiches détaillées (une fois que tu clique sur les cards),
 - la gestion des interactions (filtres, recherche, affichage des détails),
 - la gestion de la navigation interne via le hash(#) dans l’URL,
 - la mise à jour automatique de la vue en fonction de l’état de l’application.

### Section 1 : source des données
- Lignes 13–14 — CSV_URL : adresse du Google Sheets exporté en CSV (…/export?format=csv&gid=…). Le gid est le numéro de l'onglet. Pour changer de base ou d'onglet, c'est la seule ligne à modifier ; le Sheets doit rester accessible en lecture.<br>
### Section 2 : fonctions utilitaires
- Lignes 19–20 — $ et $$ : raccourcis pour trouver un élément de la page ($) ou tous les éléments correspondants ($$) à partir d'un sélecteur CSS.<br>
- Lignes 23–30 — esc : neutralise les caractères spéciaux HTML dans un texte venant de la base, pour qu'il ne casse pas la page.<br>
- Lignes 32–38 — slug : transforme un nom en identifiant d'adresse : minuscules, sans accents, tirets à la place des espaces.<br>
- Lignes 40–44 — norm : met un texte en minuscules et retire les accents. C'est ce qui rend la recherche insensible aux accents et à la casse.<br>
- Lignes 46–51 — normalizeSearch : fait la même chose que norm et n'est utilisée nulle part : peut être supprimée.<br>
- Ligne 53 — isImg : vrai si la valeur ressemble à une adresse web (http ou https), donc à une image affichable.<br>
### Section 3 : état global, traductions, thème, accessibilité, pagination
- Lignes 59–65 — Variables d'état : rows : toutes les technologies ; headers : noms des colonnes ; bySlug : retrouver une fiche par son identifiant ; expandedFacets : filtres dépliés par « Voir plus » ; openFacets : filtres ouverts en accordéon ; searchQuery : texte recherché ; speechStatusKey : message de la lecture vocale.<br>
- Lignes 68–69 — currentLang : langue active, lue dans le navigateur (fr par défaut).<br>
- Lignes 72–141 — UI_STRINGS : dictionnaire des textes de l'interface : français (73–106) et anglais (107–140). Les clés (nav_home, footer_mentions…) correspondent aux attributs data-i18n du HTML.<br>
- Lignes 143–150 — setSpeechStatus : affiche dans le panneau d'accessibilité le message de la lecture vocale (terminé, erreur, aucun texte sélectionné…) dans la langue active.<br>
- Lignes 153–179 — applyTranslations : parcourt la page et remplace les textes marqués data-i18n (ainsi que les textes grisés et les étiquettes d'accessibilité) par la traduction de la langue active.<br>
- Lignes 183–196 — updateThemeToggle : met à jour l'icône et le libellé du bouton jour/nuit.<br>
- Lignes 198–202 — setTheme : applique le thème clair ou sombre (attribut data-theme de la page) et le mémorise dans le navigateur.<br>
- Lignes 205–213 — Thème au démarrage : relit le thème mémorisé et branche le clic sur #themeToggle.<br>
- Lignes 215–240 — Panneau d'accessibilité : ouvre et ferme le panneau : clic sur le bouton, clic en dehors, touche Échap.<br>
- Lignes 243–270 — renderTemplate : copie un <template> de index.html (view-…) dans #page, n'affiche que les textes data-lang de la langue active et adapte textes grisés et textes alternatifs.<br>
- Lignes 273–281 — FACET_LABELS : les 7 filtres, nommés en français : ce sont leurs identifiants internes.<br>
- Lignes 283–292 — FACET_TITLES_EN, facetTitle : titres des filtres en anglais ; facetTitle(label) renvoie le bon titre selon la langue.<br>
- Lignes 295–326 — restoreActiveTokens, activeTokens : relit les cases cochées mémorisées dans le navigateur ; activeTokens contient, pour chaque filtre, l'ensemble des valeurs cochées.<br>
- Lignes 329–332 — Pagination : BASE_PAGE_SIZE = 12 cartes par page (ligne 329 pour changer ce nombre), page courante, clé d'historique du navigateur.<br>
- Lignes 335–341 — getCatalogPageSize : calcule le nombre de cartes par page selon le nombre de colonnes de la grille, pour que la dernière ligne soit toujours pleine.<br>
- Lignes 344–356 — setCatalogPage : change la page courante et l'inscrit dans l'historique du navigateur, ce qui fait fonctionner le bouton « précédent » du navigateur.<br>
- Lignes 359–362 — getCatalogPageFromHistory : relit la page mémorisée dans l'historique.<br>
- Lignes 365–366 — imageHeader, imageDescHeader : noms des colonnes d'image et de légende, détectés au chargement.<br>
### Section 4 : correspondance des colonnes de la base
Les colonnes sont repérées par leur nom, jamais par leur position.
- Lignes 372–383 — COL : pour chaque information du site (nom, description, besoin, technologie, âge, handicap, langue, prix, disponibilité, localisation), liste des noms de colonnes acceptés. suffix: true autorise les variantes par langue : Besoin_en en anglais, puis Besoin.<br>
- Lignes 386–390 — headersIndex : dictionnaire des noms de colonnes en minuscules.<br>
- Lignes 393–395 — findHeader : cherche une colonne par son nom exact, sans tenir compte de la casse.<br>
- Lignes 397–432 — pickHeader : trouve le vrai nom de colonne pour une information : essaie la version de la langue (Besoin_en), puis la version de base (Besoin), puis un nom approchant.<br>
- Lignes 435–439 — pickValue : lit la valeur d'une information dans une ligne, nettoyée (texte vide si absente).<br>
- Lignes 440–452 — pickImageCaption : choisit la légende de l'image (colonne Description_image, selon la langue).<br>
- Ligne 455 — nameKey : nom de la colonne qui sert de titre (Nom).<br>
### Section 5 : chargement du CSV
- Lignes 461–522 — loadCSV : télécharge le CSV avec PapaParse. Il ajoute un paramètre horaire à l'adresse pour forcer des données fraîches, supprime les lignes vides, nettoie les noms de colonnes, fabrique l'identifiant (slug) de chaque technologie, remplit bySlug, détecte les colonnes d'image, trie les technologies par ordre alphabétique, puis appelle route() pour afficher la page. En cas d'erreur, un message d'alerte s'affiche.<br>
- Lignes 525–529 — Rechargement au retour sur l'onglet : quand l'onglet redevient visible, la base est rechargée puis la page réaffichée.<br>
### Section 6 : filtres
- Lignes 535–543 — facetDefs : liste des 7 filtres : clé interne (needs, technology, age…) et titre.<br>
- Lignes 546–570 — facetValues : pour chaque filtre, liste triée de toutes les valeurs présentes dans la base. Une cellule peut contenir plusieurs valeurs séparées par des virgules.<br>
- Lignes 573–581 — toggleToken : coche ou décoche une valeur et la mémorise.<br>
- Lignes 585–590 — saveActiveTokens : enregistre les cases cochées dans le navigateur.<br>
- Lignes 594–623 — translateActiveTokens : au changement de langue, traduit les filtres cochés (par exemple Adulte devient Adult) en comparant, ligne par ligne, la cellule française et la cellule anglaise. Les listes doivent donc avoir le même nombre de valeurs dans le même ordre.<br>
- Lignes 625–631 — valuesInLang : liste des valeurs d'une cellule dans une langue donnée.<br>
- Ligne 634 — isForAllAges : vrai si la technologie est marquée « Tous publics » dans la colonne française.<br>
- Lignes 637–650 — allAgesCache, allAgesLabel : plus utilisés (reste d'une ancienne règle), peuvent être supprimés.<br>
- Lignes 652–676 — matchRow : dit si une technologie passe les filtres cochés. Règles : plusieurs valeurs cochées dans un même filtre = OU ; filtres différents = ET ; les technologies « Tous publics » passent toujours le filtre d'âge.<br>
### Section 7 : panneau de filtres, cartes et recherche
- Lignes 682–831 — buildFacets : fabrique le panneau de filtres à gauche du catalogue.<br>
- Lignes 689–701 — Case « Cochez tout / Décochez tout » : case générale en haut du panneau : coche ou décoche toutes les valeurs de tous les filtres.<br>
- Lignes 703–753 — Boucle sur les 7 filtres : pour chaque filtre : un bouton-titre (accordéon), une case « Décochez tout », une case par valeur et un bouton « Voir plus ». Seules 6 valeurs sont affichées, mais les valeurs cochées restent toujours visibles (ligne i < max || set.has(val)).<br>
- Ligne 755 — Insertion : le HTML construit est injecté dans #facetList.<br>
- Lignes 759–778 — Écouteur « tout cocher » : réagit à la case générale.<br>
- Lignes 780–795 — Écouteurs « Décochez tout » : réagit à la case de chaque filtre.<br>
- Lignes 797–808 — Écouteurs des cases : chaque case cochée met à jour activeTokens, revient à la page 1 et réaffiche.<br>
- Lignes 810–820 — Écouteurs « Voir plus / moins » : déplie la liste complète des valeurs d'un filtre.<br>
- Lignes 822–830 — Écouteurs des titres : ouvre ou ferme un filtre (accordéon).<br>
- Lignes 834–878 — card : fabrique le HTML d'une carte : image (ou « Aucune image d'illustration »), titre, description courte (sinon besoin, sinon handicap, sinon texte par défaut), lien « Voir plus » vers la fiche.<br>
- Lignes 881–999 — applyFiltersAndRenderCards : fonction centrale du catalogue : applique filtres et recherche, découpe en pages et affiche les cartes.<br>
- Ligne 885 — Panneau : reconstruit le panneau de filtres.<br>
- Lignes 889–894 — Taille de page : recalcule le nombre de cartes par page selon la largeur de l'écran.<br>
- Lignes 896–905 — Préparation de la recherche : q : texte tapé, sans accents ni majuscules ; liste des colonnes de description (non cherchées) ; liste noire SEARCH_EXCLUDED (ID_Tech, Liens_articles, Image, Description_image).<br>
- Vers la ligne 907 — Filtres cochés : rows.filter(matchRow) garde les technologies qui passent les filtres.<br>
- Vers les lignes 908–924 — Recherche par mots : si au moins 2 caractères sont tapés : le texte est coupé en mots ; on assemble en un seul texte toutes les colonnes cherchées d'une technologie ; la technologie est gardée si chaque mot apparaît quelque part, dans n'importe quel ordre.<br>
- Lignes 926–929 — Tri : ordre alphabétique des noms.<br>
- Lignes 931–945 — Pagination : nombre de pages, page courante, découpe de la liste.<br>
- Lignes 947–949 — Affichage des cartes : les cartes de la page sont injectées dans #gridRoot, ou « Aucun résultat ».<br>
- Lignes 951–965 — Images en erreur : si une image ne se charge pas, elle est remplacée par le texte « Aucune image d'illustration ».<br>
- Lignes 967–969 — Compteur : « 12 éléments » / « 12 items ».<br>
- Vers les lignes 971–988 — Barre de pages : « Page 1 / 14 » et boutons Précédent / Suivant désactivés aux extrémités.<br>
- Lignes 990–998 — Clic sur une carte : ouvre la fiche (#/repertoire/slug), au clic ou avec Entrée / Espace au clavier.<br>
### Section 8 : les pages (vues)
Chaque page est une fonction viewXxx. Les pages de texte copient un <template> de index.html ; le catalogue et les fiches génèrent leur HTML dans le JavaScript.<br>
- Lignes 1005–1015 — viewHome : affiche l'accueil. À l'envoi du formulaire de recherche, enregistre le texte dans searchQuery, ouvre #/repertoire et lance la recherche.<br>
- Lignes 1018–1041 — viewContact : affiche la page Contact. À l'envoi, le formulaire n'est pas transmis à un serveur : il ouvre le logiciel de messagerie du visiteur avec un message pré-rempli (mailto:, ligne 1039).<br>
- Lignes 1044–1062 — viewSoumettre : affiche la page Soumettre. À l'envoi, montre seulement le message de remerciement et vide le formulaire : aucune donnée n'est envoyée.<br>
- Lignes 1065–1067 — viewAbout : affiche la page À propos.<br>
- Lignes 1068–1174 — viewRepertoire : page Catalogue (détail ci-dessous).<br>
  - Lignes 1069–1072 — Préférences : relit si le panneau de filtres était visible, et la page mémorisée dans l'historique.<br>
  - Lignes 1074–1077 — Filtres ouverts : ouvre les filtres qui ont des cases cochées.<br>
  - Lignes 1079–1086 — Classes et textes : ajoute les classes catalog-active et catalog-page (mise en page du catalogue) et prépare les textes français et anglais des boutons.<br>
  - Lignes 1088–1124 — HTML de la page : barre de recherche #catalogSearchForm, panneau latéral #facetList, compteur #count (masqué à l'écran, lu par les lecteurs d'écran), grille #gridRoot, pagination #pagination.<br>
  - Lignes 1126–1129 — Repères : récupère les éléments de la page.<br>
- Lignes 1131–1137 — Envoi de la recherche : met à jour searchQuery, revient à la page 1 et réaffiche. La recherche se lance avec Entrée ou le bouton, pas à chaque lettre.<br>
- Lignes 1139–1149 — Afficher / masquer les filtres : bouton #toggleFilters, choix mémorisé dans le navigateur.<br>
- Lignes 1151–1173 — Pagination : boutons Précédent et Suivant : changent de page, réaffichent les cartes et remontent en haut de page.<br>
- Lignes 1177–1186 — Redimensionnement : si la largeur de la fenêtre change le nombre de colonnes de cartes, recalcule la page.<br>
- Lignes 1189–1311 — viewDetail : fiche détaillée d'une technologie.<br>
  - Lignes 1190–1213 — Fiche introuvable : message et lien de retour si l'adresse ne correspond à aucune technologie.<br>
  - Lignes 1215–1237 — Lecture des informations : nom, description, besoin, handicap, langues, localisation, prix, disponibilité, structure, date, et lien du site (colonne Site, URL, Lien ou Liens_articles).<br>
  - Lignes 1239–1252 — Libellés : intitulés en français et en anglais (Handicap / Disability, Besoin / Need…), écrits dans cette fonction.<br>
  - Lignes 1254–1310 — HTML de la fiche : titre, faits principaux, description, liste des métadonnées, image et légende. Une information vide n'est pas affichée.<br>
- Lignes 1314–1326 — viewPlanSite, viewMentions, viewConfidentialite : affichent les templates view-site-map, view-legal et view-privacy.<br>
### Section 9 : routeur et navigation
- Lignes 1330–1348 — setActiveNav : met en évidence le lien actif du menu et ajoute la classe home à la page d'accueil.
- Lignes 1351–1400 — route : routeur : lit ce qui suit le # de l'adresse et appelle la bonne vue (voir la correspondance des adresses dans la partie 2). Une adresse inconnue ramène à l'accueil.<br>
- Lignes 1403–1405 — renderCurrentRoute : réaffiche la page courante (utilisé quand la langue change).<br>
- Lignes 1409–1411 — scrollToPageTop : remonte en douceur en haut de la page.<br>
- Lignes 1414–1434 — Clic sur un lien interne : remonte en haut quand on clique sur un lien #/….<br>
- Lignes 1436–1440 — hashchange : à chaque changement d'adresse : remonte en haut et appelle route.<br>
- Lignes 1442–1458 — popstate : boutons précédent et suivant du navigateur dans le catalogue : relit la page mémorisée et réaffiche.<br>
### Section 10 : comportements globaux
- Lignes 1462–1486 — Sélecteur de langue : au changement : traduit les filtres cochés (translateActiveTokens), change currentLang, mémorise le choix, applique les traductions et réaffiche la page.<br>
- Lignes 1488–1495 — applyFontChoice : fixe la taille de texte de la page à 100 %, 112,5 % ou 125 % : tout texte exprimé en rem dans le CSS suit.<br>
- Lignes 1499–1513 — Sélecteur de taille : relit le choix mémorisé et réagit au menu #font.<br>
- Lignes 1515–1524 — Voix et vitesse : speechVoice (menu des voix), speechRate (vitesse 1, 1,5 ou 2) et updateSpeechRateButtons.<br>
- Lignes 1526–1538 — populateSpeechVoices : remplit le menu avec les voix installées sur l'appareil.<br>
- Lignes 1540–1602 — Lecture vocale : si le navigateur ne sait pas lire à voix haute, désactive les boutons. Sinon branche « lire la sélection », « lire la page » et « stop » ; la fonction speakText démarre ligne 1559.<br>
- Lignes 1604–1621 — #resetAccessibility : remet la taille normale, le thème clair, la vitesse 1 et la voix par défaut.<br>
- Lignes 1624–1645 — Retour en haut : affiche le bouton flottant après 200 pixels de défilement et remonte en douceur au clic.<br>
### Section 11 : démarrage
- Lignes 1647–1652 — init : lance loadCSV. Une fois la base lue, loadCSV appelle route et la première page s'affiche.<br>

### basiquement (p'tite métaphore du corp humain):
 - index.html = squelette
 - app.js = muscles et cerveau
 - style.css = maquillage, vêtements

### aide de comprehension de l'architecture du site

N'hesitez pas a faire "ctrl+maj+C" puis a survoler la page avec le curseur lorsque vous êtes sur le site de LibTech pour savoir a quelle ligne correspond chaque zone (la ligne peut se trouver dans le HTML ou dans le JavaScript). Vous pouvez ensuite faire "Ctrl+F" sur votre logiciel de traitement de texte pour retrouver l'emplacement de la ligne.
