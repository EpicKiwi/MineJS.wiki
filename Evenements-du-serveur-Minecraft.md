Les événements emits par l'objet emitter du serveur Minecraft accessible avec la fonction *getEmitter()* du fichier [[MinecraftServer.js]].

###load
Appelé lors du démarrage du serveur

###ready
Appelé lorsque le serveur est prêt

###close
Appelé quand le processus du serveur se ferme

###log
Appelé a chaque ligne de log du serveur. donne le message en argument

###info
Appelé a chaque log de type INFO du serveur.  Donne le message en argument

###warning
Appelé a chaque log de type WARN du serveur. Donne le message en argument

###error
Appelé a chaque log de type ERROR du serveur. Donne le message en argument

###badCommand
Appelé quand la commande effectuée est inconnue. Donne la commande en arguments

###playerConnect
Appelé quand un joueur se connecte au serveur. Donne le nom du joueur en arguments

###playerDisconnect
Appelé quand un joueur se déconnecte du serveur. Donne le nom du joueur en arguments