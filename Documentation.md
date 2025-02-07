# Présentation du projet

L'objectif du projet DEMOCRATIE est de permettre : 
- La récupération des votes des députés
- La récupération des votes des utilisateurs 
- La restitution de ces informations sous forme de tableau de bord

# Modèle conceptuel de données

![nomnoml](https://github.com/user-attachments/assets/3ab4ad90-5e3b-40fa-88a4-3eeade510209)
 
`[<table>resultat_vote| bawl | sing || yell | drink ]
[<table>depute| bawl | sing || yell | drink ]
[<table>groupe| bawl | sing || yell | drink ]
[<table>circonscription| bawl | sing || yell | drink ]
[<table>loi| bawl | sing || yell | drink ]
[<table>texte_loi| bawl | sing || yell | drink ]
[<table>analyse_loi| bawl | sing || yell | drink ]



[groupe]--[depute]
[circonscription]--[depute]
[depute]--vote[vote]
[vote]--[loi]
[loi]--[texte_loi]
[loi]--[analyse_loi]`