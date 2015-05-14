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
