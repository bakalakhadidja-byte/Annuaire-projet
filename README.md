**<u>Les noms membres de l'équipe</u>** : 

    -Daheur Maroua 

    -Laib Latifa Malek 

    -Bakala Khadidja 

**<u>Le lien vers le dépôt GitHub</u>** : 

https://github.com/bakalakhadidja-byte/Annuaire-projet.git 

## Les captures d'écran

### 1. Succès du pipeline CI/CD

![Pipeline CI/CD](images/pipeline.png)

### 2. Publication de l'image Docker sur GHCR

![Publication GHCR](images/ghcr.png)



**<u>1  er Problème</u> :** PowerShell bloquait l'activation de l'environnement. 

# **<u>Solution :</u>** 

<mark>Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned</mark> Cette commande autorise les scripts locaux, uniquement pour l'utilisateur courant. Elle ne change pas la sécurité de tout le PC. 

# **<u>2eme Problème : Docker ne démarrait pas.</u>** 

1. Premier symptôme : <mark>docker --version</mark> fonctionnait, mais <mark>docker run hello-world</mark> donnait l'erreur « failed to connect to the docker API ». **Cause :** Docker Desktop n'était pas lancé. **<u>Solution :</u>** ouvrir Docker Desktop et attendre « Engine running ». 

2. Deuxième symptôme : Docker Desktop affichait « Virtualization is disabled in firmware ». **Cause :** la virtualisation matérielle était désactivée dans le BIOS. **<u>Solution</u> :** redémarrer le PC, entrer dans le BIOS (sur un ThinkPad Lenovo : touche **F1** ), puis activer **Intel Virtualization Technology** (menu Security, Virtualization), sauvegarder avec **F10** . Docker a ensuite fonctionné. 

# **<u>3eme Problème:</u>** 

Le job deploy a échoué au premier essai . La commande utilisée pour récupérer l'image était docker pull ${{ needs.build.outputs.image }}:latest. Elle devait être remplacée par GitHub avec le nom de l'image publiée sur GHCR, mais cette valeur n'était pas transmise par le job build, donc elle est restée vide. La commande exécutée était alors docker pull :latest, ce que Docker ne peut pas traiter, et le job est devenu rouge. 

**Solution :** nous avons défini directement dans le job deploy la variable IMAGE_NAME="ghcr.io/${GITHUB_REPOSITORY,,}", puis utilisé docker pull "$IMAGE_NAME:latest". La variable GITHUB_REPOSITORY est fournie automatiquement par GitHub, et l'opérateur ,, convertit le nom en minuscules, ce qui est obligatoire pour Docker. Le nom de l'image ne dépend plus d'un autre job. Après un nouveau commit (« Fix Docker image reference in deploy ») et un nouveau push, les trois jobs (Build, Test, Deploy) sont passés au vert. 

