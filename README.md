# RustTrip : règles de confidentialité

*Dernière mise à jour : 2 janvier 2027*

*[English version below](#rusttrip-privacy-policy)*

RustTrip (`dev.rusttrip`) est une application Android de navigation hors ligne, basée sur
OpenStreetMap. Elle fonctionne sans compte, sans publicité et sans statistiques d'utilisation.
Le développeur de RustTrip n'a pas de serveur et ne reçoit rien de l'appli, sauf ce que tu choisis de lui
envoyer toi-même (le journal d'erreurs, par exemple).

## Ce qui reste sur ton téléphone

- **Position** : elle sert à t'afficher sur la carte, à calculer les itinéraires et à te guider.
  Pendant un guidage, l'enregistrement d'une trace, ou tant que RustTrip est sur l'écran d'une voiture,
  l'appli l'utilise aussi écran éteint ou en arrière-plan, avec une notification visible. La dernière position
  connue est gardée pour rouvrir la carte au même endroit. RustTrip ne l'envoie pas au développeur.
- **Boussole et capteurs de mouvement** : lus pour montrer la direction où tu regardes, pour que ton point
  ne bouge pas quand le téléphone est immobile, pour suivre les virages en route (gyroscope), et pour savoir si la
  voiture est arrêtée dans un tunnel. Rien n'en est gardé, à part la qualité de ces capteurs dans le journal d'activité.
- **Favoris, listes de lieux, recherches récentes, derniers types de lieux ajoutés, historique des trajets et
  traces** : enregistrés dans l'appli. Ils n'en sortent que si tu les partages ou les exportes.
- **Bilans de conduite** : pour chaque guidage en voiture, l'appli garde le parcours, avec les heures et les
  vitesses. Il est effacé avec le trajet, dans l'historique.
- **Voiture garée** : l'endroit, l'heure de fin et ta dernière position connue, pour te prévenir à temps.
  Effacés quand tu retires la voiture de la carte.
- **Fichiers que tu ouvres** (traces GPX, listes de lieux) et lieux reçus d'une autre appli : lus sur le téléphone.
- **Journal d'activité et d'erreurs** : il contient le modèle du téléphone, la version d'Android, des
  messages techniques et ce que fait l'appli (boutons touchés, écrans, qualité du GPS, étapes du
  guidage, batterie). Il ne contient ni coordonnées, ni textes cherchés, ni noms de lieux ou de rues.
  Les plus anciens sont remplacés au fur et à mesure (10 Mo au plus). Tes positions des dernières 24 h
  sont gardées dans un fichier à part. Le journal n'est envoyé que si tu appuies sur « Envoyer le journal
  d'erreurs », à la personne que tu choisis ; tes positions n'y sont jointes que si tu coches « Ajouter
  ma position ». Éteindre « Journal détaillé » (Réglages → À propos) les efface et arrête de les noter.
  Android ne les copie pas dans ta sauvegarde.

## Ce qui sort de ton téléphone

- **Téléchargement des cartes** : l'appli se connecte à GitHub. Comme pour tout site, GitHub voit
  ton adresse IP et les fichiers demandés. Ta position n'est pas transmise.
- **Mises à jour de l'appli** : la version installée depuis Google Play demande au Play Store s'il
  existe une version plus récente, selon les règles de Google.
- **Contributions à OpenStreetMap (facultatif)** : si tu connectes ton compte OpenStreetMap et que
  tu ajoutes une correction, une note ou une trace, l'appli l'envoie à OpenStreetMap avec le lieu
  concerné (pour une trace, tout le parcours). Une correction ou une note est **publique** et
  associée à ton compte OpenStreetMap ; pour une trace, tu choisis la visibilité avant l'envoi.
  L'appli garde sur le téléphone le nom du compte et l'autorisation donnée par OpenStreetMap,
  jamais ton mot de passe. Pour suivre tes notes, elle relit leur état et leurs réponses.
- **Voix du guidage** : le texte des annonces, noms de rues compris, est lu par la voix installée sur ton
  téléphone (souvent celle de Google), selon les règles de son éditeur.
- **Android Auto** : quand le téléphone est branché à une voiture, la carte, la prochaine manœuvre, l'heure
  d'arrivée et les lieux affichés passent par Android Auto, selon les règles de Google.
- **Partages et sauvegarde dans un fichier** : un lieu, une trace, une liste ou une sauvegarde va là où tu
  choisis de l'envoyer ou de l'enregistrer. La sauvegarde contient réglages, favoris, listes, historique, bilans
  et traces, jamais tes autorisations de connexion. Elle n'est pas chiffrée.
- **Localisation du téléphone** : la position est fournie par Android et, s'ils sont présents, par
  les services Google Play, selon les règles de Google.
- **Sauvegarde Android** : si tu as activé la sauvegarde de ton téléphone, Android peut copier les
  réglages, favoris, listes, historique et recherches récentes dans ton compte Google. Les traces,
  les autorisations de connexion et les contributions en attente n'y sont pas. Quand tu changes de téléphone,
  Android peut copier directement de l'un à l'autre les données de l'appli, traces et bilans compris, mais ni
  le journal d'activité, ni les autorisations de connexion, ni les contributions en attente.
- **Liens** : ouvrir un site, un numéro ou une page OpenStreetMap depuis une fiche passe par ton
  navigateur ou une autre appli, avec ses propres règles.

RustTrip ne vend aucune donnée et n'en transmet à aucun annonceur.

## Autorisations demandées

- **Position** : t'afficher sur la carte et te guider. Sans elle, la carte et la recherche fonctionnent.
- **Notifications** : guidage, trace et téléchargement en cours, rappel de stationnement.
- **Alarmes et démarrage du téléphone** : rappel de stationnement à l'heure dite, remis si le téléphone redémarre.
- **Vibrations** : prévenir avant un virage.
- **Internet** : télécharger les cartes et envoyer tes contributions, comme expliqué plus haut.
- **Installer des applis** : seulement dans la version téléchargée depuis GitHub, pour ses propres mises à jour.

## Sécurité

Les échanges avec GitHub et OpenStreetMap sont chiffrés (HTTPS). Les données de l'appli sont dans
son espace privé, auquel les autres applis n'ont pas accès.

## Durée de conservation et suppression

Les données restent sur le téléphone jusqu'à ce que tu les effaces. Tu peux supprimer trajets,
traces, favoris, listes et recherches dans l'appli, ou tout effacer en la désinstallant ou en vidant
ses données dans les réglages d'Android. La sauvegarde Android se supprime depuis ton compte Google.

Ce que tu as envoyé à OpenStreetMap se gère sur
[openstreetmap.org](https://www.openstreetmap.org), selon sa
[politique de confidentialité](https://osmfoundation.org/wiki/Privacy_Policy). Tu peux déconnecter
ton compte à tout moment dans Réglages → OpenStreetMap ; pour retirer aussi l'autorisation donnée à
RustTrip, passe par les réglages de ton compte sur openstreetmap.org.

## Enfants

RustTrip ne s'adresse pas aux enfants.

## Contact

Pour toute question sur ces règles, écris au développeur de RustTrip à l'adresse e-mail indiquée
sur la fiche de l'appli dans Google Play.

---

# RustTrip: privacy policy

*Last updated: 2 January 2027*

RustTrip (`dev.rusttrip`) is an offline navigation app for Android based on OpenStreetMap. It needs
no account and has no ads and no usage analytics. The developer of RustTrip runs no server and
receives nothing from the app, except what you choose to send yourself (the error log, for example).

## What stays on your phone

- **Location** is used to show you on the map, compute routes and guide you. During navigation or
  track recording, or while RustTrip is on a car screen, it is also used with the screen off or in the
  background, with a visible notification. The last known position is kept so that the map reopens in the same
  place. RustTrip does not send it to the developer.
- **Compass and motion sensors** are read to show which way you are facing, to keep your dot in place when the phone
  is not moving, to follow turns on the road (gyroscope), and to know whether the car has stopped in a tunnel. Nothing is
  kept from them, except how reliable they are, in the activity log.
- **Favourites, place lists, recent searches, the last kinds of places you added, trip history and tracks** are
  stored in the app and leave it only if you share or export them.
- **Driving reports**: for each trip guided by car, the app keeps the path with its times and speeds. It is
  deleted with the trip, in the history.
- **Parked car**: its place, the end time and your last known position, to warn you in time. Deleted when you
  remove the car from the map.
- **Files you open** (GPX tracks, place lists) and places received from another app are read on the phone.
- **Activity and error log**: phone model, Android version, technical messages and what the app does
  (buttons tapped, screens, GPS quality, guidance steps, battery). It contains no coordinates, no search
  text and no place or street names. The oldest entries are replaced over time (10 MB at most). Your
  positions of the last 24 hours are kept in a separate file. The log is sent only when you tap the send
  button, to the person you choose; your positions are attached only if you tick the box to add them.
  Turning off the detailed log (Settings → About) erases both and stops recording them. Android does not
  copy them to your backup.

## What leaves your phone

- **Map downloads** come from GitHub, which sees your IP address and the files requested. Your
  location is not sent.
- **App updates**: the version installed from Google Play asks the Play Store whether a newer version
  exists, under Google's own terms.
- **OpenStreetMap contributions (optional)**: if you connect your OpenStreetMap account and add a
  fix, a note or a track, the app sends it to OpenStreetMap with the place concerned (for a track,
  the whole path). Fixes and notes are **public** and linked to your OpenStreetMap account; for a
  track you choose the visibility before sending. The app keeps the account name and the
  authorisation given by OpenStreetMap on the phone, never your password. To follow your notes, it
  reads their status and replies.
- **Guidance voice**: the text of announcements, street names included, is read by the voice installed on your
  phone (often Google's), under its publisher's terms.
- **Android Auto**: when the phone is connected to a car, the map, the next manoeuvre, the arrival time and the
  places shown go through Android Auto, under Google's own terms.
- **Sharing and backup to a file**: a place, a track, a list or a backup goes where you choose to send or save
  it. The backup contains settings, favourites, lists, history, driving reports and tracks, never your sign-in
  authorisations. It is not encrypted.
- **Phone location** is provided by Android and, when present, by Google Play services, under
  Google's own terms.
- **Android backup**: if enabled on your phone, Android may copy settings, favourites, lists,
  history and recent searches to your Google account. Tracks, sign-in authorisations and pending
  contributions are not included. When you change phones, Android may copy the app's data directly from one to
  the other, tracks and driving reports included, but not the activity log, sign-in authorisations or pending
  contributions.
- **Links** opened from a place card use your browser or another app, with their own policies.

RustTrip sells no data and passes none to advertisers.

## Permissions requested

- **Location**: to show you on the map and guide you. Without it, the map and the search still work.
- **Notifications**: navigation, track and download in progress, parking reminder.
- **Alarms and phone start-up**: parking reminder at the right time, set again if the phone restarts.
- **Vibration**: a warning before a turn.
- **Internet**: to download maps and send your contributions, as explained above.
- **Installing apps**: only in the version downloaded from GitHub, for its own updates.

## Security

Exchanges with GitHub and OpenStreetMap are encrypted (HTTPS). App data is kept in the app's private
storage, which other apps cannot access.

## Retention and deletion

Data stays on the phone until you delete it. You can delete trips, tracks, favourites, lists and
searches in the app, or erase everything by uninstalling it or clearing its data in Android
settings. The Android backup can be deleted from your Google account.

What you sent to OpenStreetMap is managed on [openstreetmap.org](https://www.openstreetmap.org)
under its [privacy policy](https://osmfoundation.org/wiki/Privacy_Policy). You can disconnect your
account at any time in Settings → OpenStreetMap; to also withdraw the authorisation given to RustTrip, use
your account settings on openstreetmap.org.

## Children

RustTrip is not directed at children.

## Contact

For any question about this policy, write to the developer of RustTrip at the email address shown on
the app's Google Play page.
