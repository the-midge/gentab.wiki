# Documentation des fichiers .m
## Fonctions
L'entête doit être commenté de la façon suivante:    


    % nom_de_la_fonction.m
    %
    %     USAGE:   
    %       [argout1, argout2]=nom_de_la_fonction(argin1, argin2)   
    %<tab>ATTRIBUTS:    
    %<tab><tab>argout1:     Description de ce qu'est cette variable et de son format   
    %          argout2:     idem   
    %   
    %          argin1:      Description de ce qu'est cette variable et de son format   
    %          argin2:      Préciser si la variable est optionnelle on nom et si oui sa valeur par défaut  
    %    
    %     DESCRIPTION:   
    %       Cette fonction est basée sur tel principe. Elle utilise permet de renvoyer quelquechose à partir  d'autre   
    %       chose.  
    %     BUT:    
    %       Cette fonction sert à ceci dans le cadre de telle fonctionnalité.    

***

## Scripts
Au début de ce projet, beaucoup de fonctionnalités sont écrites dans des scripts mais il faudrait limité ceci (changer les anciens et ne pas en créer de nouveau.) Leur documentation ce fait ainsi:

    % nom_du_script.m
    % 
    %     DESCRIPTION:
    %       Ce script est basée sur tel principe. Il utilise tels variable déjà présent dans le workspace et  
    % permet de produire quelque chose d'autre.
    %   
    %     BUT:   
    %       Ce script sert à ceci dans le cadre de telle fonctionnalité.   

Il faut penser à supprimer (clear) les variables "locales" utilisées uniquement dans le script.