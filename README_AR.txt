TESCA MAINTENANCE – VERSION INTERFACE V4 / PROJET ANDROID

Cette archive contient le projet Android Capacitor et la nouvelle version de l’interface.

Nouveautés de cette version :
- Tableau de bord avec un seul diagramme vertical en colonnes : temps d’arrêt (minutes) par machine.
- Filtrage des statistiques : depuis le début, mois en cours, 30 derniers jours ou 7 derniers jours.
- Gestion des comptes par le Super Admin avec les profils : Technicien maintenance, GAP, Superviseur maintenance, Superviseur production, Responsable UAP, Responsable maintenance et Directeur général.
- Les techniciens consultent leurs propres interventions ; les profils d’encadrement peuvent consulter l’historique global et les statistiques.
- Gestion des machines : ajout d’une machine et de son atelier depuis Administration.
- Export de sauvegarde incluant les interventions et la configuration des machines.

Machines déjà configurées :
- MOUSSAGE : C3, C4, C5, C6
- GARNISSAGE : P1 à P7, L1 à L4
- AUTRES ÉQUIPEMENTS : Bagging, Fer à repasser

Identité :
- Nom : TESCA MAINTENANCE
- App ID : com.tesca.maintenance

GÉNÉRATION APK :
1. Décompresser cette archive.
2. Créer un dépôt GitHub et téléverser le contenu du dossier tesca_android_project sur la branche main.
3. Ouvrir Actions dans GitHub.
4. Lancer le workflow « Build TESCA MAINTENANCE APK ».
5. Télécharger l’Artifact « TESCA-MAINTENANCE-APK » après réussite du build.
6. Décompresser l’Artifact et installer app-debug.apk sur Android.

LIMITES IMPORTANTES AVANT UTILISATION EN PRODUCTION :
- Cette version est un projet Android prêt pour compilation, pas un fichier APK déjà compilé.
- Les comptes, machines et interventions sont encore stockés localement sur chaque téléphone. Ils ne sont PAS partagés automatiquement entre plusieurs téléphones.
- La base de données centrale, la synchronisation entre utilisateurs et l’authentification sécurisée côté serveur restent à connecter et à tester avant déploiement officiel.
- L’ajout des rôles dans cette interface attribue des profils d’affichage, mais ne remplace pas une véritable sécurité serveur.
- L’APK debug est destinée aux essais internes. Pour une diffusion officielle, il faudra produire une version release signée.
