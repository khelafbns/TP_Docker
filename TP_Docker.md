Exo1:
Q1. D'après le message de hello-world, Docker réalise ces étapes :

Le client Docker contacte le démon Docker.
Le démon télécharge l'image hello-world depuis Docker Hub, car elle n'existe pas en local.
Le démon crée un conteneur à partir de cette image et exécute le programme qu'elle contient.
Le démon envoie la sortie du programme au client, qui l'affiche dans le terminal.

Q2. -i garde STDIN ouvert, ce qui permet de taper des commandes. -t alloue un pseudo-terminal, ce qui donne un affichage de terminal normal. On les utilise ensemble pour un shell interactif.

Q3. Un conteneur vit tant que son processus principal (PID 1) tourne. Ici c'est sh. Quand tu fais exit, le shell se termine, donc le conteneur s'arrête.

Q4. Oui, /fichier-test existe toujours. Le conteneur a été arrêté, pas supprimé. Sa couche inscriptible, qui contient le fichier, est conservée, et docker start la réutilise.

Q5. Non, le fichier n'existe plus. docker rm supprime le conteneur et sa couche inscriptible. Le nouveau docker run crée un conteneur neuf à partir de l'image alpine, qui n'a jamais été modifiée. On en conclut que les données d'un conteneur sont éphémères : elles disparaissent avec lui, et l'image reste immuable. D'où l'intérêt des volumes (exercice 2).

Q6. --rm supprime automatiquement le conteneur à sa sortie. Après exit, il n'apparaît donc pas dans docker ps -a, ce qui évite d'accumuler des conteneurs arrêtés.

Q7. L'adresse IP est celle que tu lis dans docker inspect (typiquement 172.17.0.2, sur le réseau bridge par défaut). Le mapping de ports est 80/tcp -> 0.0.0.0:8080 : le port 80 du conteneur est publié sur le port 8080 de l'hôte.

Q8. docker run crée un nouveau conteneur à partir d'une image et exécute une commande dedans. docker exec exécute une commande dans un conteneur déjà en cours d'exécution : il ne crée rien de nouveau (on s'en sert pour ouvrir un shell dans web, par exemple).

Q9. Non, la modification n'est pas conservée. Elle avait été écrite dans la couche inscriptible de l'ancien conteneur. En faisant docker rm, cette couche est supprimée. Le nouveau conteneur repart de l'image nginx, qui n'a pas changé. Les volumes (exercice 2) permettent de conserver ce type de modification.

Q10. Sans -it, le conteneur n'a pas d'entrée standard ouverte ni de terminal. Le programme attend une réponse au clavier (input()), ne reçoit rien (fin de fichier), et se termine, souvent avec une erreur. Dans docker ps -a, il apparaît avec le statut Exited. 

Q11. Une image est un modèle en lecture seule (le programme et ses dépendances empaquetés). Un conteneur est une instance en cours d'exécution (ou arrêtée) créée à partir d'une image, avec en plus une couche inscriptible. On peut créer plusieurs conteneurs à partir d'une même image, comme plusieurs objets à partir d'une même classe.

Exo2:
Partie A — Sans volume

Q1. 
Un conteneur écrit dans sa couche inscriptible (writable layer), posée au-dessus des couches en lecture seule de l'image. Cette couche appartient au conteneur. docker rm la supprime, et le fichier /data.txt disparaît avec elle. Le deuxième docker run crée un nouveau conteneur à partir de l'image alpine d'origine, qui ne contient pas ce fichier. On obtient donc cat: can't open '/data.txt': No such file or directory.

Partie B — Volume nommé

Q2. 
Oui, persistant s'affiche. Le fichier a été écrit dans le volume mes-donnees, pas dans la couche du conteneur. Le volume est géré par Docker et son cycle de vie est indépendant de celui des conteneurs. Le premier conteneur est supprimé grâce à --rm, mais le volume reste. Le second conteneur monte le même volume sur /data et y retrouve le fichier.

Q3. Un cas d'usage réel du partage d'un volume entre deux conteneurs
Il y en a plusieurs :

Logs : une application écrit ses logs dans un volume, et un conteneur « sidecar » (Fluentd, Filebeat, Promtail) les lit pour les envoyer vers un système centralisé.
Fichiers uploadés : un backend (par exemple NestJS) enregistre les fichiers envoyés par les utilisateurs dans un volume, et un conteneur nginx les sert directement en statique.
Build et service : un conteneur génère des fichiers (un build front, des certificats Let's Encrypt avec certbot), et nginx les sert depuis le même volume.
Partie C — Bind mount

Q4. 
Oui, il suffit de recharger la page. Un bind mount n'est pas une copie : le dossier /usr/share/nginx/html du conteneur pointe directement vers le dossier ex2/site de l'hôte. nginx relit le fichier à chaque requête, donc il sert la version modifiée sans redémarrage. C'est pour cela qu'on utilise les bind mounts en développement.

Q5. 
Le montage est fait avec l'option :ro (read-only). Le dossier est en lecture seule côté conteneur, et toute écriture est refusée avec Read-only file system. C'est une mesure de sécurité : un serveur web n'a pas besoin d'écrire dans ses fichiers statiques, et ainsi un conteneur compromis ne peut pas modifier le code source de l'hôte.

Q6. Volume nommé vs bind mount

Critère	Volume nommé	Bind mount
Gestion par Docker	Oui : créé, listé, inspecté et supprimé avec docker volume ...	Non : c'est un simple dossier de l'hôte, que Docker ne gère pas
Emplacement	Zone gérée par Docker (/var/lib/docker/volumes/<nom>/_data)	N'importe quel chemin de l'hôte, choisi par l'utilisateur
Syntaxe	-v mes-donnees:/data	-v /chemin/absolu:/data
Portabilité	Bonne : ne dépend pas de l'arborescence de l'hôte	Faible : dépend du chemin et de l'OS de l'hôte
Contenu initial	Si le volume est vide, il est pré-rempli avec le contenu de l'image	Le dossier de l'hôte masque le contenu de l'image
Cas d'usage typique	Données persistantes en production : bases de données, uploads	Développement (code source en direct), fichiers de configuration
Partie D — Persistance PostgreSQL

Commande à relancer à l'étape 11, identique à celle de l'étape 9 :

bash
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16-alpine

Q7. 
Oui, la table etudiants contient toujours Amine et Lina. PostgreSQL stocke ses fichiers de données dans /var/lib/postgresql/data, et ce dossier est monté sur le volume pgdata. docker rm -f détruit le conteneur, mais pas le volume. Le nouveau conteneur remonte pgdata et y trouve un cluster déjà initialisé. L'entrypoint de l'image saute alors l'initialisation (initdb) et PostgreSQL démarre sur les données existantes.

Q8. 
docker volume inspect pgdata affiche le champ "Mountpoint": "/var/lib/docker/volumes/pgdata/_data".
Avec Docker Desktop (Windows ou macOS), ce chemin se trouve dans la machine virtuelle Linux de Docker (WSL2 sous Windows), et non directement sur le disque C:.

Partie E — Sauvegarde du volume

Commande de sauvegarde (étape 12) :

bash
docker run --rm \
  -v pgdata:/source:ro \
  -v "$(pwd)":/backup \
  alpine tar czf /backup/pgdata-backup.tgz -C /source .

Ce que fait chaque partie :

-v pgdata:/source:ro monte le volume à sauvegarder, en lecture seule par précaution.
-v "$(pwd)":/backup monte le dossier courant de l'hôte, où l'archive sera déposée.
tar czf ... -C /source . crée une archive gzip du contenu du volume.
--rm supprime le conteneur Alpine temporaire à la fin.

Pour une sauvegarde cohérente, arrêtez PostgreSQL avant (docker stop pg), puis relancez-le après (docker start pg). Si vous copiez les fichiers pendant que la base écrit, l'archive peut être incohérente.