# Documentation des fichiers .m
## Fonctions
L'entête doit être commenté de la façon suivante:    


`    % nom_de_la_fonction.m   \n
    %     BUT:    \n
    %       Cette fonction sert à ceci dans le cadre de telle fonctionnalité.    \n
    `    \n

***

## Scripts
Au début de ce projet, beaucoup de fonctionnalités sont écrites dans des scripts mais il faudrait limité ceci (changer les anciens et ne pas en créer de nouveau.) Leur documentation ce fait ainsi:

`% nom_du_script.m`
`% `
`%     DESCRIPTION:`
`%       Ce script est basée sur tel principe. Il utilise tels variable déjà présent dans le workspace et permet de %       produire quelque chose d'autre. `
`%`
`%     BUT:`
`%       Ce script sert à ceci dans le cadre de telle fonctionnalité.`

Il faut penser à supprimer (clear) les variables "locales" utilisées uniquement dans le script.