# Cahier des Charges : Suivi de la Santé et des Activités Physiques  

## Objectif Général  
Développer une base de données **MongoDB** pour gérer le suivi des activités physiques et des données de santé des adhérents.  
Le système permettra de :  
- Suivre leurs performances  
- Gérer leurs objectifs  
- Stocker les informations liées à leur santé (poids, IMC, etc.)  

La structure sera optimisée pour effectuer des **analyses, agrégations et opérations CRUD** sur les données, avec une gestion sécurisée des utilisateurs.  

---

## Partie 1 : Des opérations  

1. **Créer un adhérent** nommé `"John Doe"`, âgé de `35 ans`, avec :  
   - Poids actuel : `80 kg`  
   - Taille : `180 cm`  
   - Assigné au coach ayant l'**ID 1**  
   - Date d'inscription : **aujourd'hui**  

2. **Mettre à jour le poids** de l'adhérent ayant l'email `jane.doe@example.com` à **65 kg**.  

3. **Supprimer l'adhérent** ayant l'**ID 5** ainsi que **toutes ses activités et objectifs associés**.  

4. **Ajouter un objectif** de type `"Distance"` :  
   - Valeur cible : `100 km`  
   - Statut : `"En cours"`  
   - Pour l'adhérent ayant l'**ID 3**  

5. **Ajouter une activité** de type `"Cyclisme"` pour l'adhérent ayant l'**ID 2** :  
   - Durée : `45 minutes`  
   - Distance : `15 km`  
   - Calories brûlées : `400`  

6. **Supprimer toutes les activités** de l'adhérent ayant l'**ID 4**.  

7. **Ajouter un coach** nommé `"Sarah Brown"`, spécialisé en `"Fitness"`, avec un **numéro de téléphone valide**.  

8. **Associer l'adhérent** ayant l'**ID 7** au coach ayant l'**ID 2**.  

9. **Supprimer le coach** ayant l'**ID 3** et **réassigner ses adhérents** au coach ayant l'**ID 1**.  

10. **Calculer le nombre total de calories brûlées** par chaque adhérent.  

11. **Identifier le type d'activité** le plus fréquent parmi tous les adhérents.  

12. **Trouver les 3 adhérents** ayant réalisé le plus d'activités au cours des **6 derniers mois**.  

13. **Calculer la distance totale parcourue** par tous les adhérents, regroupée **par type d'activité**.  

14. **Calculer le pourcentage d'objectifs atteints** par rapport au total des objectifs fixés pour chaque adhérent.  

15. **Afficher les adhérents ayant atteint 100% de leurs objectifs**.  

16. **Permettre des recherches rapides** sur les spécialités des coachs.  

17. **Calculer le total des calories brûlées** par un utilisateur pour un **mois donné**.  

18. **Calculer la moyenne des calories brûlées** par type d'activité *(ex. course, natation)*.  

19. **Identifier les adhérents ayant brûlé plus de 10 000 calories** sur une période donnée.  

20. **Afficher les activités regroupées par type**.  

21. **Lister les adhérents ayant atteint au moins 3 objectifs**.  

22. **Afficher le pourcentage d'objectifs atteints**.  

23. **Total des calories brûlées par type d'activité**.  

24. **Afficher le type d'activité le plus populaire** parmi tous les utilisateurs.  

25. **Total des calories brûlées par adhérent**.  

26. **Effectuer une recherche optimisée** permettant de trouver **toutes les activités** réalisées par un adhérent spécifique sur une période donnée.  

27. **Effectuer une recherche optimisée** sur les emails des adhérents.  

28. **Optimiser les recherches** pour trouver les coachs spécialisés en `"Fitness"`.  

---

## Partie 2 : Gestion des Utilisateurs et Privilèges  

Cette partie concerne la **gestion des utilisateurs et des privilèges** pour sécuriser l’accès aux données.  

### Création des utilisateurs MongoDB avec des privilèges spécifiques :  

- **Administrateur** :  
  - Accès **complet** à toutes les collections.  

- **Coach** :  
  - Accès **uniquement en lecture** aux données des adhérents encadrés.  
  - Accès **complet** à la collection **"activités"**.  

- **Adhérent** :  
  - Accès **en lecture** sur ses propres données *(objectifs, activités, plans nutritionnels)*.  
  - Accès **en écriture** pour **mettre à jour son poids et ses objectifs**.  

