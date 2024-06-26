# Processus de migration 2.3.0 vers 2.4.0

## Modification du bloc de connexion
1. Supprimer l'ancien bloc de connexion
2. Ajouter le nouveau : BFS Login/Lockout

## Modification des templates HTML
### J'ai le thème enfant "beflex-child". Le bloc de connexion se trouve dans l'entête par défaut.
1. Copier le code de l'entête avec le nouveau bloc de connexion
2. Remplacer le code du fichier header.html se trouvant dans le dossier "block-template-parts"

### J'ai le thème enfant "beflex-child". Le bloc de connexion ne se trouve pas dans l'entête par défaut.
1. Copier le code du template où se trouve le bloc de connexion
2. Remplacer le code dans le fichier correspondant dans le thème (dossier block-template-parts ou block-templates)

### Je n'ai pas le thème enfant "beflex-child"
1. Ne rien faire

***