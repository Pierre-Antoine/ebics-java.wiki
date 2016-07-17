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

On lance ensuite le script de création d'utilisateur avec les bons paramètres. 

## Téléchargement d'un fichier