>**ATTENTION** ce tutoriel est sorti il y a peu de temps. Il a surement des erreurs, je vous invite donc à m'en informer si vous en trouvez une.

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
var chatLog = new Application.back({
	id: 		"chatLog",
	name: 		"ChatLog",
	description: 	"Permet aux joueurs de notifier les admins",

	init: 		function(){});
	}
});

module.exports = chatLog;
```

Ce code n'est pas très compliqué a comprendre. Dans un premier temps on crée un nouvel objet Application d’arrière-plan en faisant appel au constructeur `back()` du fichier [[Application.js]] et on lui donne en argument un objet comprenant les paramètres de notre application puis on exporte l'objet obtenu.

On retrouve alors l'identifiant, le nom , la description et un autre parametre `init` sous forme d'une fonction. la fonction `init` est appelée lors du démarrage du serveur sur chacune des applications qu'elle soit graphique ou d’arrière-plan juste après avoir initialisé le fichier [[MinecraftServer.js]] et avant de lancer le serveur web. C'est ici que le code de notre application va se trouver et c'est pour cela que je ne vais pas redonner le code de base dans le reste du tutoriel mais que je me contenterais de donner le contenu de la fonction `init`.

###LogMatch
Pour détecter les message des utilisateurs nous allons utiliser les LogMatchs. C'est *choses* sont des directives données au serveur minecraft qui permettent d'appeler une fonction quand une ligne du log du serveur correspond a une chaîne de caractère ou a une expression régulière.

Nous devons alors commencer par voir ce qu'il apparaît quand un joueur envoie le message désiré.

    [13:36:57] [Server thread/INFO]: <EpicKiwi> @minejs J'ai besoin d'aide je ne sait pas comment utiliser la commande /spawn !

Tout d’abord il faut savoir que notre expression régulière ne se basera que sur le message du log tout le reste est nettoyé par le processus. On aura alors une expression régulière permettant de correspondre a ceci:

    <EpicKiwi> @minejs J'ai besoin d'aide je ne sait pas comment utiliser la commande /spawn !

Et magie

    /<.+> @minejs .+/i

On cherche donc n'importe quoi entre <> suivis d'un espace et de `@minejs` suivis d'un espace puis suivi de n'importe quoi et on fini avec un `i` pour rendre l'expression insensible a la casse. Vous ne savez pas comment j'ai trouvé sa ? Il est impossible d'explique la totalité des expressions régulières ici mais vous pouvez toujours aller voir le tutoriel sur [Open classrooms](http://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/les-expressions-regulieres-1-2).

Entrons alors dans le vif du sujet. On vas tout d'abort commencer par déclarer le logMatch sur le serveur Minecraft à l'aide de la fonction `addLogMatch()` contenu dans le fichier [[MinecraftServer.js]] on obtien alors le code suivant : 

```javascript
MinecraftServer.addLogMatch(/<.+> @minejs .+/i,function(mess){});
```

> N'oubliez pas d'importer le fichier [[MinecraftServer.js]] au début du code avec `var MinecraftServer = require(__dirname+"/../../core/MinecraftServer");`

Le premier argument est l'expression régulière tandis'que le second correspond à la fonction de callback appelée quand une ligne correspond à l'expression régulière donnée avec comme argument le message qui correspond.

On vas donc dans cette fonction extraire le message du joueur à l'aide d'un `.replace()` : 

```javascript
var message = mess.replace(/<.+> @minejs (.+)/i,"$1");
```

La variable message contient donc le message du joueur à l'administrateur MineJS. Je vais sauter cette étape mais n’hésitez pas à tester avec un `console.log(message)` ou avec un `Logger.log(message)` du fichier [[Logger.js]].

###Notifier
Passons maintenant à la notification des administrateurs. On souhaite notifier tout les administrateurs connectés à MineJS. En parcourant la documentation de Socket.io on constate qu'il faut émettre un événement depuis le IO général pour faire un broadcast complet. Pour se faire nous allons importer le fichier [[MineJS.js]] le cœur du système qui nous permet d'obtenir cette précieuse variable à l'aide de sa fonction `getIo()` qui renvoie l'objet IO global.

```javascript
var MineJS = require(__dirname+"/../../core/MineJS");
```

Pour notifier il faut déclencher l’événement `notif` avec comme argument un objet de ce type : 

```javascript
{
    type: //Type de notification
    message: //Message à afficher
}
```

Le type peut être de type info,error,check et message. Tout ces types on leur couleur et icone associés que je vous laisse découvrir :wink:. Nous allons ici simplement envoyer une notification de type message avec comme seul message ce que dit le joueur on se retrouve alors avec l’instruction suivante :

```javascript
MineJS.getIo().emit("notif",{type:"message",message:message});
```

Apres un petit test on obtiens ce que l'on cherchait
![Notification](https://dl.dropboxusercontent.com/u/50252996/Karton/notif.png)

###Conclusion
On constate que l'on peut créer une application d’arrière-plan facilement a l'aide des différentes librairies du cœur. Bien sur notre application reste basique mais on peut imaginer diverses améliorations comme afficher le nom du joueur qui pose la question mais je vous laisse faire.

Je vous donne le code complet en guise de conclusion

```javascript
var Application = require(__dirname+"/../../core/Application");
var MinecraftServer = require(__dirname+"/../../core/MinecraftServer");
var MineJS = require(__dirname+"/../../core/MineJS");

var chatLog = new Application.back({
	id: 			"chatLog",
	name: 			"ChatLog",
	description: 	"Permet aux joueurs de notifier les admins",

	init: 			function(){
		MinecraftServer.addLogMatch(/<.+> @minejs .+/i,function(mess){
			var message = mess.replace(/<.+> @minejs (.+)/i,"$1");
			MineJS.getIo().emit("notif",{type:"message",message:message});
		});
	},
});

module.exports = chatLog;
```