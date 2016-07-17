# Fonctionnement de l'outil

Par défaut, l'outil va créer une arborescence de fichiers dans la home de l'utilisateur qui exécute le script. Dans le dossier ebics de l'utilisateur, on trouvera donc les dossiers suivants :


    └── client
        ├── downloads
        ├── log
        ├── serialized
        ├── ssl
        └── users
            └── USERXXX
                ├── keystore
                ├── letters
                └── traces

## Création d'un nouveau client

Lorsque l'on veut ajouter un nouvel utilisateur, on crée un dossier avec l'ID de l'utilisateur dans le dossier users. On dépose dans le dossier keystore le certificat P12 associé (exemple : USERXXX.p12).  

On lance ensuite le script bialx-ebics-creation.bat de création d'utilisateur avec les bons paramètres. 

**Lors d'une première utilisation du script, il faut créer l'arborescence suivante au préalable et y déposer le fichier P12 : /ebics/client/users/USER_ID/keystore. Le reste de l'arborescence sera créé automatiquement.**

## Téléchargement d'un fichier

On paramètre correctement le script bialx-ebics-telechargement.bat. Le fichier cible est ensuite disponible dans le dossier downloads de l'arborescence. Il peut arriver que des erreurs du type 'Connection reset' apparaissent, mais elles n'empêchent pas le téléchargement du fichier.