# Clair — carnet de tension artérielle

Application statique en HTML, CSS et JavaScript, sans serveur applicatif ni dépendance à installer. Trois mesures le matin et trois le soir, moyennes, graphique d’évolution, historique, plusieurs profils locaux et mode sombre.

## Tester sur ordinateur avec VS Code ou Zed

1. Décompresser l'archive et ouvrir le dossier dans VS Code ou Zed.
2. Ouvrir un terminal dans ce dossier et lancer **une** des commandes suivantes :

```bash
# Python 3
python3 -m http.server 8000
# Sous Windows, si nécessaire : py -m http.server 8000
```

Ou, avec Node.js installé (le paquet est téléchargé à la première utilisation) :

```bash
npx --yes serve -l 8000 .
```

3. Aller sur <http://localhost:8000>. Arrêter le serveur avec Ctrl+C.

L'ouverture directe de `index.html` peut afficher le carnet, mais ne permet pas de tester correctement le fonctionnement hors ligne ou l'installation. Utiliser un serveur local. Vous pouvez aussi utiliser l'extension Live Server de VS Code.

## Publier avec GitHub Pages

1. Créer un dépôt GitHub, puis envoyer **le contenu du dossier** à la racine du dépôt : `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` et ce README.
2. Sur GitHub, ouvrir **Settings → Pages**. Sous **Build and deployment**, choisir **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`, et enregistrer.
3. Attendre la publication et ouvrir l'adresse HTTPS affichée par GitHub, généralement `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/` (la casse du nom compte). La première visite requiert une connexion.
4. **Android :** dans Chrome, utiliser le menu du navigateur puis « Installer l'application » ou « Ajouter à l'écran d'accueil », selon le navigateur. **iPhone :** dans Safari, toucher Partager, puis « Sur l'écran d'accueil ». Les intitulés varient selon la version.

Le navigateur met en cache les fichiers de l'application : après une première visite réussie, elle peut être ouverte hors connexion. La disponibilité de l'installation dépend du navigateur. Les tests sur un autre appareil du réseau local via une adresse IP HTTP permettent l'affichage, mais pas nécessairement l'installation ou le service worker ; privilégier GitHub Pages en HTTPS.

## Données et sauvegardes

- Les profils et relevés restent dans le stockage local du navigateur, sur l'appareil utilisé. Ils ne sont pas envoyés sur GitHub et ne sont pas synchronisés. Un profil n'est pas un compte : il n'est pas protégé par mot de passe.
- **Sauvegarder** télécharge un fichier JSON contenant tous les profils et toutes leurs données ; conserver ce fichier privé, en lieu sûr. **Restaurer** remplace tous les profils déjà présents sur l'appareil après confirmation. Cela permet notamment de transférer les données vers un smartphone.
- **Exporter en CSV** ne concerne que le profil sélectionné ; le CSV est destiné à la consultation ou au partage, pas à la restauration dans l'application.
- Effacer les données du navigateur, changer de navigateur, d'appareil, de domaine ou parfois installer l'application peut donner accès à un stockage distinct ou effacer les données. Prévoir une sauvegarde JSON et vérifier son contenu avant toute migration. Une copie en fichier ne chiffre pas les données.
- Si la version précédente de Clair a été utilisée **sur la même origine dans le même navigateur**, les relevés existants sont repris dans « Mon profil ». Ils ne migrent pas automatiquement entre `localhost`, `file://` et GitHub Pages.

Pour une mise à jour des fichiers, publier les nouveaux fichiers et incrémenter `clair-shell-v4` dans `sw.js` si vous voulez forcer le renouvellement du cache. Après une mise à jour, fermer et rouvrir l'application si nécessaire.

## Santé

Ce carnet ne pose pas de diagnostic et ne remplace pas un professionnel de santé. Suivre son protocole de mesure et ne pas modifier son traitement sans avis médical. En cas de symptômes inquiétants ou de résultat inhabituel, demander un avis médical ; en cas d'urgence en France, appeler le 15 ou le 112.
