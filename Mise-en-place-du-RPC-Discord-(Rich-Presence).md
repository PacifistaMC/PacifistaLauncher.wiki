# Implémenter le RPC de Discord au launcher
Ce wiki permet de découvrir comment implémenter le RPC de Discord au Pacifista Launcher. Voici à quoi il devrait ressembler:

![RPC Discord - Pacifista](https://cdn.discordapp.com/attachments/723567685543264396/1175834864956756009/image.png?)

# Prérequis
Pour implémenter le RPC, il faudra un Bot Discord. Son nom sera celui du RPC ("Pacifista Minecraft" dans l'image ci-dessus). Pour cela:
1. Rendez vous sur le site [Discord Developers](https://discord.com/developers/applications).
2. Cliquer sur le bouton **Nouvelle Application** en haut à droite.
3. Définissez le nom de l'Application. Il sera modifiable plus tard. Son nom sera, comme dis plus tôt, le nom de l'activité en cours sur Discord.
4. Cochez la case validant que vous acceptez les [ToS Du développement sur Discord](https://discord.com/developers/docs/policies-and-agreements/terms-of-service) et la [Politique des développeurs](https://discord.com/developers/docs/policies-and-agreements/developer-policy) puis cliquez sur **Créer**.
5. Vous devrez être dirigé sur la page de l'application. Si ce n'est pas le cas, naviguez sur la page où elle a été crée et cliquez dessus.
6. Vous pouvez désormais copier **l'identifiant (ID) de l'application**. Sauvegardez le, il sera utile.
7. Dans la partie **Présence Riche > Atouts artistiques**, vous pouvez dès à présent uploader des images: au moins une petite et une grande. Elles seront affichées dans l'activité de l'utilisateur et ne peuvent être affichées **que si uploadées sur le site**, en mentionnant leur noms.
8. Dans la partie **Présence Riche > Visualiseur**, vous pouvez voir et modifier des paramètres pour comprendre et customiser le rendu final. Vous aurez aussi la possibilité de comprendre comment les images fonctionnent avec des menus déroulants.

# Implémentation de l'application du RPC dans le launcher
1. Ouvrez le fichier `src/assets/js/ipcconstants.js` et définissez la variable `DISCORD_RPC_CLIENT_ID` par l'ID de l'application récupéré plus tôt.
2. Si vous souhaitez customiser plus en détail le RPC, ouvrez le fichier `src/assets/js/discordRPC.js`. La variable `options` définie dans le début du fichier correspond aux options du RPC. Voici [un exemple de RPC avec Electron](https://github.com/discordjs/RPC/blob/master/example/main.js)