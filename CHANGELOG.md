# Changelog — SMS Reminder for Amelia

Toutes les modifications notables du plugin sont documentées ici.
Format : [version] — date · description

---

## [1.4.0] — 2026-08-11

Version corrective critique. **Mise à jour fortement recommandée pour toute
installation utilisant SMS Partner.**

### Le problème

Sur une installation en production, chaque cliente a reçu **7 à 9 fois le même
rappel** pendant 21 jours. Diagnostic complet, remonté depuis les logs :

SMS Partner a commencé à renvoyer ses statuts d'accusé de réception
**capitalisés** — `{"status":"Delivered"}` au lieu de `delivered` — aux alentours
du 22 juillet 2026. Le code du plugin n'avait pas changé.

`isset()` étant sensible à la casse, la correspondance de statut tombait dans le
cas par défaut et enregistrait **chaque SMS correctement délivré en `failed`**.
Le garde anti-doublon ne considérant comme « déjà envoyé » que les statuts
`pending` et `delivered`, le rendez-vous redevenait éligible à chaque passage du
cron — jusqu'à ce qu'il sorte de la fenêtre de rappel.

Aucun échec d'API, aucune erreur réseau : le seul déclencheur était une
majuscule dans la réponse d'un tiers.

### Corrigé

- **Correspondance de statut insensible à la casse** sur toutes les passerelles
  (SMS Partner, Twilio), avec vocabulaire élargi (`sent`, `buffered`, `expired`,
  `rejected`).
- **Un statut non reconnu ne modifie plus rien.** `handle_dlr()` retourne `null`,
  et le core laisse la ligne intacte. Auparavant, tout statut inconnu était
  interprété comme un échec — le comportement exact qui a causé l'incident.
  C'est la correction la plus importante : elle protège contre le *prochain*
  changement de format d'une passerelle, pas seulement celui-ci.
- **Garde anti-doublon fondé sur `sms_message_id`**, plus sur le statut. Un
  identifiant de message renvoyé par la passerelle prouve que l'envoi a été
  accepté ; le statut, lui, peut être dégradé après coup par un accusé de
  réception. Les lignes `skipped` bloquent également le renvoi (un numéro
  invalide ne se corrige pas tout seul).
- **OVH** : un `bstatus` non numérique était converti en `0` par le cast `(int)`,
  donc lu comme « délivré ». Une charge utile inexploitable laisse désormais la
  ligne intacte.
- **Webhook DLR** : une charge utile inexploitable renvoie `200 ok/ignored` au
  lieu de `400`, sans toucher à la ligne. Les passerelles cessent de réessayer
  indéfiniment sur une erreur qui ne se résoudra pas.

### Ajouté — protection structurelle

- **Contrainte `UNIQUE (appointment_id, appointment_datetime, reminder_slot)`.**
  Même si toute la logique applicative échouait, la base refuserait la seconde
  ligne. C'est la garantie de dernier recours.
- **Migration de réparation**, automatique et idempotente :
  - les lignes `failed` porteuses d'un `sms_message_id` sont remises en
    `delivered` — elles n'étaient en échec qu'à cause de l'accusé mal interprété ;
  - les doublons existants sont **archivés dans `{prefix}srfa_logs_dupes_backup`**
    avant suppression, puis la contrainte UNIQUE est posée. Aucune donnée perdue.

Vérifiée sur une base de production réelle : 896 lignes, 707 doublons archivés,
0 doublon restant, contrainte posée sans erreur.

### Leçon retenue

Le format de réponse d'un tiers est une entrée non fiable. Deux règles
appliquées partout dans cette version : normaliser avant toute comparaison, et
ne jamais traiter « je ne comprends pas cette valeur » comme « c'est un échec ».

---

## [1.3.0] — 2026-04-15

### Ajouté — Passerelles SMS multiples 🎉
- **Architecture gateway** : abstraction propre dans `includes/` avec interface `SRFA_Gateway_Interface` et registry `SRFA_Gateway_Registry`.
- **OVH SMS** : nouvelle passerelle complète (auth signée OVH API v1.0, endpoint `/sms/{service}/jobs`, fetch auto du timestamp serveur, clause STOP optionnelle, DLR par webhook).
- **Twilio** : nouvelle passerelle complète (REST API v2010-04-01 Messages, Basic Auth Account SID + Auth Token, support From number ou Messaging Service SID, StatusCallback DLR).
- Dans Réglages → SMS Reminder : sélecteur de passerelle en haut, blocs de configuration dynamiques par passerelle, URL de webhook DLR affichée pour chaque passerelle.
- Colonne `Gateway` dans la page Logs, avec badge coloré par passerelle.
- Les passerelles tierces peuvent s'enregistrer via le filtre `srfa_gateways`.

### Modifié
- `srfa_send_reminder()` délègue désormais à la passerelle active (aucun code SMS Partner dans le core).
- Endpoint DLR scindé par passerelle : `/wp-json/srfa/v1/sms-delivery/{gateway_id}` (l'ancien `/sms-delivery` continue de fonctionner pour SMS Partner, rétrocompatibilité).
- Colonne `sms_message_id` élargie à 128 caractères (Twilio SID = 34 chars, OVH peut être long).

### BDD — Migration automatique
- Ajout de la colonne `gateway VARCHAR(32) DEFAULT 'smspartner'` dans `srfa_logs` (anciens logs marqués `smspartner`).
- Options : `active_gateway` ajouté avec valeur par défaut `smspartner`. L'ancienne config (`api_key`, `sender`, `sandbox` au niveau racine) est migrée automatiquement vers `gateway_smspartner`.
- Les `define()` dans `wp-config.php` (`SRFA_API_KEY`, `SRFA_SENDER`, `SRFA_SANDBOX`) restent honorés quand `active_gateway = smspartner`.

### i18n
- +30 nouvelles chaînes traduites en français (credentials OVH, Twilio, descriptions des passerelles, etc.).
- `.pot`, `fr_FR.po` et `fr_FR.mo` régénérés (171 chaînes au total).

---

## [1.2.0] — 2026-04-14

### Ajouté
- **Internationalisation complète** : toutes les chaînes utilisateur sont désormais wrappées dans les helpers i18n WordPress (`__()`, `esc_html__()`, etc.) avec le text-domain `sms-reminder-for-amelia`.
- **Langue source passée à l'anglais** (convention WordPress.org).
- **Traduction française complète** (`fr_FR.po` + `fr_FR.mo`) fournie dans `/languages/` — aucun changement visible pour les utilisateurs francophones, le français reste la langue affichée.
- **Fichier `.pot` de référence** (`languages/sms-reminder-for-amelia.pot`) pour que n'importe quel traducteur puisse créer sa propre locale (Loco Translate, Poedit, WPML, etc.).
- Hook `load_plugin_textdomain()` au démarrage pour charger les traductions depuis `/languages/`.
- Le plugin est désormais compatible avec les systèmes de traduction automatique WordPress, [translate.wordpress.org](https://translate.wordpress.org/), Loco Translate, WPML, Polylang, TranslatePress.

### Technique
- ~140 chaînes uniques extraites et traduites.
- Les `error_log()` internes (côté développeur) restent non traduits, comme le veut la convention WP.

---

## [1.1.0] — 2026-04-14

### Ajouté
- **Deux slots de rappel par RDV** : SMS 1 (obligatoire) + SMS 2 optionnel, chacun avec son propre timing et son propre message.
- **Timings prédéfinis** : `10 min / 30 min / 1h / 2h / 4h / 8h / 12h / 24h / 48h` avant le RDV.
- **Template de message indépendant par slot** — par exemple SMS 1 détaillé 24h avant, SMS 2 court 1h avant.
- **Aperçu live par slot** dans la page Réglages, avec compteur de caractères et segments SMS.
- Colonne **`Slot`** dans la page Logs (badge bleu pour SMS 1, violet pour SMS 2) pour identifier facilement l'origine de chaque envoi.
- Affichage des **slots actifs** dans le bloc "Informations système" de la page Réglages.

### Modifié
- Le cron boucle désormais sur chaque slot actif. Dedup par `(appointment_id, appointment_datetime, reminder_slot)` : report de RDV → tous les slots actifs renvoient un SMS ; SMS 1 et SMS 2 sont totalement indépendants.
- Fenêtre de recherche recalculée depuis l'offset du slot + fréquence du cron, au lieu de valeurs figées 23h–25h.
- Nouveau schéma de table : colonne `reminder_slot TINYINT(1)` avec index dédié.

### Migration automatique
- Installs v1.0 : la colonne `reminder_slot` est ajoutée (anciens logs marqués `slot=1`) au chargement suivant.
- Options v1.0 (`message_template`, `reminder_hours_min`, `reminder_hours_max`) converties en structure `slots[]` : l'ancien template devient le message de SMS 1 à 24h, SMS 2 reste désactivé.

### Breaking changes
- Les clés d'option `message_template`, `reminder_hours_min`, `reminder_hours_max` sont supprimées (remplacées par `slots`). La migration est transparente pour les installs existantes.

---

## [1.0.0] — 2026-04-13

Première version publique du plugin, développée par **Capitaine Site — Agence experte WordPress** (https://capitainesite.com/).

### Fonctionnalités
- Envoi automatique de SMS de rappel 24h avant chaque rendez-vous Amelia Booking, via la passerelle **SMS Partner**
- Lecture directe des tables Amelia (`amelia_appointments`, `amelia_customer_bookings`, `amelia_users`, `amelia_services`, `amelia_locations`)
- Comparaison de la fenêtre de rappel en UTC (alignée avec le stockage interne d'Amelia)
- Détection des reports de RDV : si la date/heure change après envoi, un nouveau SMS part automatiquement
- Template de message entièrement personnalisable avec variables (`%customer_full_name%`, `%appointment_start_time%`, etc.)
- Page de réglages complète dans `Réglages → SMS Reminder` : clé API, sender, mode sandbox, template, fenêtre de rappel, fréquence du cron (1 à 60 min), rétention des logs
- Page de logs dans `Outils → SMS Reminder Logs` avec statuts, statistiques et bouton "Exécuter maintenant"
- Endpoint REST `/wp-json/srfa/v1/sms-delivery` pour les accusés de réception (DLR) SMS Partner
- Support des `define()` dans `wp-config.php` pour environnements multi-serveurs (`SRFA_API_KEY`, `SRFA_SANDBOX`, `SRFA_SENDER`)
- Purge hebdomadaire automatique des anciens logs
- Formatage intelligent des numéros français (0X, +33X, 0033X)

### À venir
- Support de passerelles SMS supplémentaires (OVH SMS, Twilio, etc.) via une architecture extensible
- Publication sur WordPress.org (version gratuite)
- Templates multilingues
- Notifications email en cas d'échec critique
