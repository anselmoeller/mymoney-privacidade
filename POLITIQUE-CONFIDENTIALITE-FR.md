# Politique de confidentialité — Paz Financeira 3.0.0

Révision : 16 décembre 2026

## Où sont mes données ?

Les données restent sur votre appareil. La synchronisation locale est facultative. Les taux de change, la reconnaissance vocale du système, la publicité et d’autres services connectés peuvent utiliser Internet. La disponibilité dépend de la plateforme et des autorisations.

## Que se passe-t-il si je fais un don ?

Les dons par Pix sont facultatifs. Vérifiez le destinataire dans votre application bancaire. L’établissement financier traite le paiement selon sa politique. Un don ne supprime pas la publicité et ne débloque aucune fonction.

## Synchronisation locale

La synchronisation volontaire relie des appareils Android (10 ou supérieur) et Windows autorisés sur le même réseau privé. Windows est l’hôte. L’association traite identifiants et secrets de liaison et de base, IP et port locaux, empreinte du certificat, empreintes de données, état des échanges et conflits ; le transport TLS 1.3 vérifie le certificat associé. Écritures, notes, tâches et enregistrements compatibles peuvent être transférés selon les capacités négociées, permissions, fichiers disponibles et limites. L’automatisation dépend de l’état et de la disponibilité des applications. Aucun serveur de synchronisation du développeur n’est utilisé. Révoquer une liaison empêche les échanges futurs sans effacer les copies reçues. PIN et licence ne sont pas synchronisés. Conservez une sauvegarde indépendante.

## Budget familial et importation

Les outils traitent localement les données de planification d’achats, prévisions, diagnostic, abonnements, saisie rapide, budget familial et dettes. L’import lit les fichiers OFX, QFX, CSV et XLSX compatibles sélectionnés, pouvant contenir dates, montants, descriptions et identifiants d’opérations ; vérifiez avant enregistrement, sans identifiants bancaires. Le budget familial peut stocker noms ou pseudonymes, revenus, contributions, dépenses et objectifs et partager un résumé chiffré en lecture seule avec une clé séparée. Ce n’est pas un compte familial en ligne. Vérifiez le contenu et transmettez la clé séparément ; les destinataires peuvent conserver des copies, non révocables à distance. Les estimations ne garantissent pas de résultat.

## Windows : données et licences

Sous Windows, les bases structurées utilisent AES-256-GCM avec clé protégée par le stockage sécurisé Windows (Electron safeStorage/DPAPI) ; le PIN facultatif comporte 8 à 16 chiffres. L’audio ne reçoit pas automatiquement la même protection. Windows Hello n’est pas annoncé comme disponible. Enregistrement, transcription locale compatible et OCR dépendent des autorisations et ressources ; des WAV temporaires peuvent subsister après un incident. La dictée Win+H peut utiliser des services en ligne selon les réglages. Sous Windows, les sauvegardes utilisent un code PIN distinct de 8 à 16 chiffres et le chiffrement AES-256-GCM avec scrypt. La sauvegarde automatique exige que l’application soit ouverte et déverrouillée. Les rappels peuvent apparaître sur l’écran verrouillé. Microsoft peut traiter les données de compte, d’appareil et d’installation pour la distribution et les mises à jour. La version Windows n’utilise ni AdMob ni télémétrie distante du développeur. Les taux de change facultatifs utilisent des codes de devises, pas les soldes. Les données restent jusqu’à suppression ; supprimez les exports séparément. Le développeur ne peut effacer ni restaurer les bases locales à distance.

## Diagnostics et annonces facultatifs

Sur Android officiel, Analytics, Crashlytics, Performance Monitoring et communications FCM sont facultatifs, indépendants et désactivés par défaut. Le diagnostic local ne transmet pas ses données. Les services autorisés peuvent traiter événements d’usage, identifiants techniques, données appareil et connexion, incidents, mesures et sujets linguistiques selon leur finalité. Montants, PIN, notes, images et audio ne sont pas ajoutés intentionnellement. Le retrait n’efface pas les données déjà reçues ; des composants techniques du SDK peuvent continuer à fonctionner. La publicité AdMob et la vérification des achats sont décrites ci-dessous.

## 1. Application et finalité

Cette politique concerne Paix Financière (anciennement MyMoney, MeuDinheiro et MiDinero), développée par Anselmo Eller, identifiant Android com.anspro.mymoney.app, version 3.0.0. Elle permet de gérer dépenses, revenus, notes, enregistrements vocaux, tâches, journal et objectifs d’épargne. Elle ne constitue ni une banque, ni un courtier, ni un service de paiement bancaire.

Les données personnelles essentielles sont stockées sur l’appareil. Aucun compte en ligne auprès du développeur n’est nécessaire pour les créer ou les conserver.

## 2. Informations saisies

Selon les fonctionnalités utilisées, l’application conserve localement montants, dates et états de paiement, sources de revenus, tâches et rappels, textes des notes et du journal, objectifs d’épargne, enregistrements vocaux, textes reconnus dans les photos, langue, pays, devise, thème et préférences d’accès.

Le code PIN facultatif d’accès comporte 8 à 16 chiffres. Un PIN enregistré est également nécessaire pour certaines opérations de sauvegarde protégée et la gestion des fichiers audio. Évitez de placer des mots de passe bancaires ou des numéros complets de carte dans les notes.

## 3. Stockage local et sécurité

Les données structurées des profils (dépenses, revenus, notes textuelles et tâches) sont chiffrées au repos avec AES-256-GCM. Les clés de chiffrement sont conservées dans le stockage sécurisé du système d’exploitation. Certaines préférences d’interface utilisent des protections différentes.

Les fichiers audio enregistrés se trouvent dans l’espace privé de l’application, mais ne bénéficient pas automatiquement du même chiffrement que les bases structurées. Le PIN, le code de récupération et la biométrie utilisent des mécanismes de sécurité propres à l’appareil. L’application ne reçoit ni ne conserve vos empreintes digitales.

Aucune protection ne supprime entièrement les risques, notamment sur un appareil modifié ou insuffisamment protégé.

Le panneau « Diagnostic et utilisation locale » des paramètres conserve sur cet appareil des compteurs approximatifs d’ouvertures, de consultations de fonctions et d’opérations, ainsi qu’une liste limitée de codes d’erreur techniques. Les compteurs sont dans des préférences locales; les codes sont conservés dans un espace sécurisé du système. Aucun PIN, montant financier, contenu de note, identifiant de profil, message d’erreur ou trace de pile n’y est enregistré. Rien de cela n’est envoyé au développeur ni à un service d’analyse. Ces données peuvent être effacées séparément et ne mesurent pas les installations Google Play.

## 4. Voix, transcription, caméra et OCR

Avec l’autorisation du microphone, vous pouvez enregistrer des mémos vocaux sur votre appareil. La transcription d’un fichier déjà enregistré, lorsqu’elle est disponible, nécessite une reconnaissance sur l’appareil sans traitement audio sur le réseau; un modèle local compatible doit être installé, et certains formats peuvent rester incompatibles. La dictée en direct est une fonction distincte et peut utiliser des services du système ou de tiers qui traitent la voix en ligne, selon la configuration.

La reconnaissance de texte sur une photo (OCR) s’effectue localement. L’image originale n’est pas jointe automatiquement à la note; l’application tente de supprimer ses fichiers temporaires, mais le système ou d’autres applications peuvent garder leurs propres copies. Seul le texte que vous décidez d’enregistrer est conservé.

Vous pouvez supprimer plusieurs notes et enregistrements. Cette suppression locale n’efface pas les copies déjà partagées ou exportées.

## 5. Sauvegardes et exportations

Toutes les fonctions sont gratuites, y compris les sauvegardes manuelles et automatiques, les restaurations illimitées et la synchronisation locale. Sous Android, Pro supprime uniquement la publicité. Sous Windows, tous les outils sont gratuits, sans publicité ni achat supplémentaire. Les sauvegardes portables v4 utilisent AES-256-GCM et scrypt ; une clé aléatoire est protégée par le PIN et le code de récupération valides à la création. Les nouvelles copies automatiques utilisent ces identifiants et le dossier local choisi ; les anciennes exigent leurs identifiants d'origine. Modifier le PIN ne réécrit pas les fichiers existants. Les copies sont tentées lorsque l’application est ouverte ou reprend, sans garantie à l’arrêt. .mymoney exclut l’audio ; .myaudio et .myaudiopack sont des exports séparés protégés par l’identifiant approprié. Restaurez les données avant d’importer l’audio. PDF, TXT et audio partagé directement ne sont pas automatiquement protégés par le PIN. Vous gérez leur stockage et leur suppression. La sauvegarde système Android reste désactivée. Les sauvegardes ne transfèrent pas Pro. Le développeur ne fournit pas de sauvegarde cloud.

## 6. Publicité et choix de confidentialité

Dans la version gratuite, Google AdMob peut diffuser des annonces. Selon votre appareil, vos choix et les politiques de Google, les fournisseurs publicitaires peuvent traiter l’adresse IP, les identifiants d’appareil ou publicitaires, des données d’interaction et des diagnostics pour diffuser, mesurer et sécuriser les annonces et prévenir la fraude.

L’application utilise Google User Messaging Platform (UMP) pour demander ou actualiser le consentement lorsque la région l’exige. Elle vérifie l’autorisation UMP avant de demander des annonces; l’option de préférences publicitaires apparaît dans les paramètres si nécessaire. Les bannières sont demandées comme non personnalisées, mais des données techniques peuvent tout de même être traitées. Un refus requis pour la publicité n’empêche pas d’utiliser les fonctions personnelles.

Les utilisateurs Pro reconnus ne voient pas de bannières. Les paramètres publicitaires, y compris les traitements liés à l’âge, relèvent du SDK Google Android. Ni les données financières, ni les notes, ni les fichiers audio ne sont envoyés au réseau publicitaire par l’application.

### Firebase Analytics, Crashlytics et Performance Monitoring — facultatifs

Dans la version Android officielle, Paix Financière propose trois services distincts de Google Firebase : Analytics (statistiques d’utilisation), Crashlytics (diagnostic des incidents) et Performance Monitoring (mesures de performance). Chacun peut être autorisé ou refusé séparément dans Paramètres → Vos données et confidentialité → Autorisations et consentements. La collecte de ces trois services est désactivée par défaut et ne doit être activée qu’après le choix correspondant. Lors de la première utilisation ou après une mise à jour, un message peut inviter à examiner les options ; ouvrir cette page ou choisir « Plus tard » ne vaut pas consentement. Ces choix sont indépendants des préférences publicitaires AdMob.

Si Analytics est autorisé, Google peut recevoir des événements d’utilisation (premières ouvertures, sessions, écrans consultés), la version de l’application, le modèle et le système de l’appareil, un identifiant d’instance et, selon le SDK et ses paramètres, des identifiants publicitaires et une localisation approximative déduite de l’adresse IP. Ces données servent à comprendre l’utilisation et à améliorer l’expérience. Aucun montant financier, libellé de compte, texte de note ou autre contenu saisi n’est volontairement inclus.

Si Crashlytics est autorisé, Google peut recevoir des rapports de plantage et d’erreurs non fatales, des traces techniques d’exécution, des identifiants d’installation et des informations sur l’application, le système et l’appareil afin de résoudre les problèmes de stabilité. Les diagnostics personnalisés se limitent à des codes techniques prédéfinis. L’application n’y ajoute pas volontairement de PIN, soldes, textes, fichiers audio ou documents.

Si Performance Monitoring est autorisé, Google peut recevoir les durées de démarrage, d’affichage et d’opérations surveillées ainsi que des mesures de performance et de réseau (durée des requêtes et adresses des services, sans paramètres d’URL ni contenu des requêtes). Des informations techniques de l’appareil, la version, des identifiants d’installation et une localisation approximative peuvent aussi être traités. Les mesures personnalisées utilisent des noms techniques fixes, sans contenu financier ou personnel.

Refuser ou retirer une autorisation n’empêche pas d’utiliser les fonctions financières, les notes, les tâches, les sauvegardes locales ou Pro. Le retrait arrête la collecte future du service concerné, mais n’efface pas automatiquement les données déjà reçues par Google. Des composants d’infrastructure Firebase, notamment Firebase Installations, peuvent utiliser des identifiants techniques pour fonctionner ; désactiver les événements ne supprime donc pas nécessairement tout traitement technique des SDK. Google peut traiter ces données selon ses règles de conservation et de transfert international. Consultez les politiques de confidentialité de Google et de Firebase ; pour les données contrôlées par le développeur, utilisez le contact indiqué sur cette page.

[Firebase: Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy).

## 7. Achats Pro et prévention de la fraude

Google Play traite le paiement du produit permanent Pro; l’application ne reçoit pas le numéro complet de votre carte. Pour vérifier ou restaurer la licence, elle envoie via HTTPS à son serveur de vérification sur Google Cloud l’identifiant du produit, le jeton d’achat Google Play, un identifiant aléatoire de requête et un jeton temporaire Play Integrity.

Le serveur vérifie la propriété, l’état et la confirmation de l’achat via Google Play Developer API. Il ne reçoit ni PIN, ni opérations financières, ni notes, ni enregistrements. Google Play, Play Integrity et Google Cloud peuvent traiter indépendamment des données techniques, adresses IP et journaux d’accès pour leur fonctionnement et la prévention de fraude, selon leurs propres conditions de conservation et de transfert international.

La licence peut être revérifiée après un changement d’appareil, un remboursement ou une restauration. Play Integrity peut limiter les achats sur des appareils non certifiés ou insuffisamment sécurisés.

## 8. Notifications et autorisations

Avec votre accord, l’application programme des rappels locaux susceptibles d’afficher le titre et la date d’une facture, note ou tâche dans les notifications; certaines informations peuvent apparaître sur l’écran verrouillé. Vous pouvez les désactiver dans l’application ou Android. Leur ponctualité dépend des autorisations et des restrictions d’économie de batterie.

Les autorisations caméra, microphone, notifications, biométrie et sélection de fichiers sont demandées lorsque la fonction correspondante est utilisée. Pour les sauvegardes automatiques, l’accès persistant se limite au dossier local choisi et peut être révoqué dans Android ou en désactivant la fonction.

Le panneau Autorisations et consentements explique et propose des actions individuelles pour la caméra, le microphone, les notifications, les alarmes exactes, la biométrie, la sélection de photos et fichiers, les préférences publicitaires et les trois services Firebase. Il n’existe aucun bouton « Tout autoriser ». Lorsque l’accès dépend d’Android, l’application présente sa demande système ou ouvre les paramètres de l’appareil ; la sélection de fichiers ou dossiers n’est demandée qu’au besoin. Certaines fonctions peuvent être indisponibles sans leur autorisation, mais les fonctions financières principales restent accessibles.

## 9. Taux de change et services tiers

Une carte facultative de l’écran d’accueil consulte des taux de change indicatifs via l’API Frankfurter. Seuls les codes de devise nécessaires sont envoyés, jamais les soldes, montants de compte ou notes. Le fournisseur peut recevoir des données techniques de connexion, dont l’adresse IP.

Les liens ouverts volontairement (YouTube, politique, magasin, assistance) et les mises à jour Google Play relèvent des politiques de leurs fournisseurs. Services principaux : Google (Play, Billing, Play Integrity, AdMob/UMP, Google Cloud) et Frankfurter selon l’usage. Consultez aussi la politique de confidentialité de Google.

[Google Privacy Policy](https://policies.google.com/privacy?hl=fr)

## 10. Conservation et suppression

Les données locales sont conservées jusqu’à suppression, effacement des données de l’application ou désinstallation. Supprimez catégories et profils dans les paramètres ; les exports et copies reçues sur d’autres appareils doivent être supprimés séparément. Le développeur ne gère ni compte ni serveur central de synchronisation et ne peut lire, récupérer ou effacer à distance les bases locales. La conservation technique externe dépend des fournisseurs et obligations légales. Contactez l’adresse de cette politique pour exercer vos droits applicables (accès, rectification, effacement, etc., notamment RGPD et LGPD). N’envoyez pas de PIN ou données financières au support. Les sites officiels sont hébergés sur GitHub Pages, qui peut traiter des données techniques d’accès, comme l’adresse IP. Les vidéos et liens externes, dont YouTube et les boutiques, relèvent des politiques de leurs fournisseurs.

## 11. Enfants et adolescents

L’application ne vise pas spécifiquement les enfants. Elle doit être utilisée selon la classification d’âge Google Play et, le cas échéant, avec la supervision d’un responsable. Elle ne fournit pas de services financiers réglementés.

## 12. Droits, modifications et contact

Vous pouvez consulter, corriger et supprimer vos propres données locales dans l’application. Selon les lois applicables, notamment la LGPD brésilienne et le RGPD européen/britannique, vous pouvez exercer des droits concernant les données personnelles éventuellement traitées par le développeur. Pour les choix publicitaires, utilisez également les préférences disponibles et les outils du fournisseur. L’assistance ne peut pas récupérer les données locales chiffrées sans accès à votre appareil.

Cette politique peut être actualisée lors de modifications de fonctions, de fournisseurs ou d’obligations légales. La date ci-dessus indique la dernière révision.

## 13. Responsable et contact

Développeur et contact pour la confidentialité : Anselmo Eller — moneyproapp@gmail.com.

[moneyproapp@gmail.com](mailto:moneyproapp@gmail.com)

## Communications officielles facultatives — Firebase Cloud Messaging

Dans les versions Android compatibles, Paix Financière peut envoyer des communications générales sur les mises à jour, la maintenance et les nouveautés via Firebase Cloud Messaging (FCM) de Google. Cette option est désactivée par défaut et nécessite une activation volontaire dans le Centre de notifications ainsi que l’autorisation Android appropriée.

Avec votre accord, Firebase peut traiter un jeton technique d’inscription et des identifiants d’installation, le sujet lié à la langue choisie dans l’application, l’adresse IP et des informations techniques de l’appareil et de livraison. Ces données servent à distribuer les messages. Aucun solde, dépense, PIN, contenu de note, enregistrement ou sauvegarde n’est inclus dans les messages FCM. Le développeur ne gère pas de base de données de jetons personnels.

Les messages suivent la langue choisie dans l’application, qui peut différer de la langue d’Android. En cas de changement, l’application tente d’abord de quitter l’ancien sujet puis de rejoindre le nouveau. Hors ligne, les changements et désinscriptions peuvent attendre le retour de la connexion. La livraison n’est pas garantie ; les messages peuvent apparaître sur l’écran verrouillé suivant les réglages du téléphone.

Vous pouvez désactiver les communications à tout moment dans le Centre de notifications. Cette option est distincte des rappels locaux, des autorisations Analytics, Crashlytics et Performance Monitoring et des préférences publicitaires. Google traite les données techniques selon ses politiques de confidentialité. Aucun achat Pro n’est requis.

[Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy)

[Politique de confidentialité](https://anselmoeller.github.io/mymoney-privacidade/fr/) · [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

## Téléchargez Paz Financeira dans les boutiques officielles

- [Android — Google Play](https://play.google.com/store/apps/details?id=com.anspro.mymoney.app)
- [Windows — Microsoft Store](https://apps.microsoft.com/detail/9N6FN4RZTFW4)

## 3.0.0 · Politique de confidentialité

Version de référence 3.0.0. Vérifiez la version disponible dans chaque boutique.

Sur Android, la dictée de notes en direct utilise le service vocal du système, qui peut traiter la voix en ligne selon le fournisseur et les réglages. Dans la version 3.0.0, la saisie rapide privilégie la reconnaissance locale ; si elle est indisponible, vous pouvez choisir explicitement le service du système après un avertissement sur le traitement en ligne possible. La transcription de fichiers enregistrés compatibles reste locale. Sur Windows, la reconnaissance intégrée utilise un moteur local compatible. La disponibilité dépend du microphone, des autorisations, de la langue et des modèles installés. Le transfert des enregistrements sur le réseau local est distinct et facultatif, uniquement si activé. Les sauvegardes compatibles peuvent conserver les préférences et la progression de découverte ; elles ne transfèrent ni PIN, ni licence, ni identifiants de synchronisation.
