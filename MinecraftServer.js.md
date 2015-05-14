Le fichier MinecraftServer.js permet le contrôle du serveur minecraft

###Init()
Anitialise le serveur minecraft. Elle vas charger les versions disponibles, charger la configuration et démarrer le serveur si spécifié dans le configuration global de MineJS.
Il n'est pas recommandé d'utiliser cette fonction dans les applications.

###run()
Démarre le serveur si celui ci est installé

###stop()
Arrête le serveur

###toggle()
Démarre le serveur si celui ci est éteins ou l’arrête s'il est allumé

###reboot()
Redémarre le serveur

###IsRunnin()
Renvoie true si le serveur est lancé false si non

###sendCommand([string])
Envoie une commande au serveur

###isOutdated()
Retourne true si le serveur doit être mis a jour false si non

###install()
Télécharge le serveur à jour et génère une configuration. Cela supprimera le dossier d'installation au préalable si celui ci existe déjà

###update()
Supprime l’exécutable et télécharge la nouvelle version de celui ci.

###getConfig()
Retourne l'objet config du serveur contenant les valeurs données en parametre au serveur Minecraft dans le fichier server.properties

###setConfig([Object])
Redéfinis l'objet config du serveur. Il est recommendé d'utiliser *saveConfig()* apres avoir utiliser cette fonction.

###loadConfig()
Charge la configuration du serveur (server.properties) dans la variable config. Renvoie false si le chargement a échoué et true si non.

###saveConfig()
Sauvegarde le contenu de la variable config dans le fichier server.properties en suivant la nomenclature (clé = valeur)

###addLogMatch([string|regExp],[function])
Ajoute un LogMatch. A chaque ligne de log du serveur minecraft la chaîne de caractère ou l'expression régulière est comparée a cette ligne et la fonction callback est appelée si il y a correspondance avec comme argument la ligne de log sous forme de chaîne de caractère.Retourne l'identifiant du logMatch.

###removeLogMatch([int])
Supprime le logMatch d'identifiant donné en argument.

###getPath()
Retourne le chemin absolu vers le dossier contenant l'executable du serveur.

###getVersion()
Retourne la version actuelle du serveur Minecraft

###getEmitter()
Retourne l’émetteur d’événements du serveur Minecraft. Voir [[Evenements du serveur Minecraft]]

###getOnlinePlayer()
Retourne un tableau des joueurs en ligne

###getState()
Retourne le code d'état du serveur
 * 0 : Hors ligne
 * 1 : Chargement
 * 2 : En ligne