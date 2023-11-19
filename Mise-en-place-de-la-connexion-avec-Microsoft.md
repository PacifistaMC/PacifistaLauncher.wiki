# Connexion avec Microsoft
Pour se connecter avec Microsoft, il faudra un Client Azure.
## Récupérer l'ID du Client Azure
1. Aller sur le site https://portal.azure.com/.
2. Entrer **Azure Active Directory** dans la barre de recherche.
3. Naviguer jusqu'à **Inscriptions d'applications** dans la partie gauche (sous la partie _Gérer_).
4. Cliquer sur **Nouvelle inscription**.
    - Définir **Nom** par le nom du launcher (**Pacifista Launcher** par exemple).
    - Définir **Types de comptes pris en charge** sur _Comptes dans un annuaire d'organisation (tout locataire Microsoft Entra ID – Multilocataire) et comptes Microsoft personnels (par exemple, Skype, Xbox)_.
    - Laisser vide l'**URI de redirection**.
    - Inscrire l'application.
5. La page de gestion de l'application devrait s'afficher. Sinon, naviguer en arrière vers **Inscription d'applications** et sélectionner l'application qui vient d'être crée.
6. Cliquer sur **Authentification** dans la partie gauche (sous la partie _Gérer_).
7. Cliquer sur **Ajouter une plateforme**.
    - Sélectionner **Applications de bureau et mobiles**.
    - Choisir `https://login.microsoftonline.com/common/oauth2/nativeclient` comme **URI de redirection**.
    - Sélectionner **Configurer** pour ajouter la plateforme.
8. Aller sur **Certificats & secrets**
    - Sélectionner **Secrets client**.
    - Cliquer sur **Nouveau secret client**.
    - Définir une description.
    - Cliquer sur **Ajouter**.
9. Naviguer sur la page **Vue d'ensemble**.
10. Copier l'`ID d'application (client)`.
## Ajouter L'ID du Client Azure au code
Dans le fichier `app/assets/js/ipcconstants.js`, il y a la variable `AZURE_CLIENT_ID`. Il faut la définir par l'ID récupéré plus tôt.
Maintenant, on peut relancer le launcher et s'y connecter. Un message d'erreur apparaitra, c'est car l'application n'est pas autorisée pour l'instant. Il faut pour Microsoft de l'activité sur l'application avant de pouvoir l'autoriser. **Il est obligatoire de s'y connecter avant de demander l'autorisation.**
## Demander l'autorisation à Microsoft
1. Compléter toute les étapes de cette page.
2. Remplir [ce formulaire](https://aka.ms/mce-reviewappid) avec les informations requises. N'oubliez pas qu'il s'agit d'un nouvel ID d'application à approuver. L'ID Client (_Client ID_) et l'ID locataire (_Tenant ID_) peuvent être trouvés sur la page _Vue d'ensemble_ de l'application sur le portail Azure.
3. Laisser du temps à Microsoft pour valider l'application.
4. Une fois la validation donnée par Microsoft, laisser jusqu'à 24 heures pour que les changements s'appliquent.

On peut maintenant se connecter avec Microsoft au launcher.

Références:
- https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app
- https://help.minecraft.net/hc/en-us/articles/16254801392141

Wiki originel (traduit en français): https://github.com/dscalzi/HeliosLauncher/blob/master/docs/MicrosoftAuth.md
