>**ATTENTION** ce tutoriel n'est pas terminé. Il maque surement des choses, je vous invite donc à m'en informer si vous trouvez un erreur.

Bonjour,
Dans ce tutoriel je vous propose de créer un application d’arrière-plan très simple nommée ChatLog. Cette application permet d'envoyer une notification a toutes les connexions Socket à MineJS des qu'un joueur en jeu tape dans le chat un message du type `@MineJS J'aime node !`.

###Prérequis
MineJS étant développé avec NodeJS il est important de connaitre javascript et la plateforme NodeJS. De plus la communication client-serveur se fait en temps réel à l'aide de socket.io qui malgré sa simplicité demande tout de même a être connu. Vous savez tout faire ? alors on y va :smile: 

###L’architecture d'une application
Une application est composés des éléments suivants a définir avant de commencer à coder:
* Un identifiant qui doit être unique et ne doit contenir ni espace ni caractère spéciaux. Ici : *chatLog*
* Un nom qui sera visible a l'utilisateur. Ici : *ChatLog*
* Une description qui, en une phrase, explique l'utilité de cette application. Ici : *Permet aux joueurs de notifier les admins*

Au niveau des dossier il faut créer un dossier dans le dossier apps du **nom de votre identifiant** et **un fichier js du même nom** a l’intérieur.

Mon dossier apps ressemble alors a ceci : 

	Apps/
	    chatLog/
	        chatLog.js
	    config/
	    minejs/
	    setup/

###Le code de base
Commençons tout d’abord par inclure le fichier de base pour la création d'application : [[Application.js]]. pour se faire un petit require qui pointe vers le dossier core

```javascript
var Application = require(__dirname+"/../../core/Application");
```

Pour chaque fichier du cœur que l'on utilisera il faudra les indure comme cela et on aura ainsi accès a leur fonctions au travers de l'objet représenté ici par la variable `Application`.
Maintenant place a la création de l'application.

```javascript
var config = new Application.back({
	id: 		"chatLog",
	name: 		"Chat Log",
	description: 	"Permet de notifier MineJS des qu'un joueur precede une phrase du chat par @MineJS",

	init: 		function(){});
	}
});
```

Ce code n'est pas très compliqué a comprendre. Dans un premier temps on crée un nouvel objet Application d’arrière-plan en faisant appel au constructeur `back()` du fichier [[Application.js]] et on lui donne en argument un objet comprenant les paramètres de notre application.

On retrouve alors l'identifiant, le nom , la description et un autre parametre `init` sous forme d'une fonction. la fonction `init` est appelée lors du démarrage du serveur sur chacune des applications qu'elle soit graphique ou d’arrière-plan juste après avoir initialisé le fichier [[MinecraftServer.js]] et avant de lancer le serveur web. C'est ici que le code de notre application va se trouver.