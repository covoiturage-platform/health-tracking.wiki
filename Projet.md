## 1. Création d'un adhérent

```js
db.adherents.insertOne({
  nom: "John Doe",
  age: 35,
  poids_actuel: 80,
  taille: 180,
  coach_id: "1",
  date_inscription: new Date(),
});
```

![Création d'un adhérent](./1.png)

## 2. Mise à jour du poids d'un adhérent

```js
db.adherents.updateOne(
  { email: "jane.doe@example.com" },
  { $set: { poids_actuel: 65 } }
);
```

![Mise à jour du poids](./2.png)

## 3. Suppression d'un adhérent et ses données associées

```js
// Suppression de l'adhérent
db.adherents.deleteOne({ _id: "5" });

// Suppression des activités associées
db.activites.deleteMany({ utilisateur_id: "5" });

// Suppression des plans_nutrition associées
db.plans_nutrition.deleteMany({ adherent_id: "5" });

// Suppression des coachs associées
db.coachs.updateOne({ adherents: "5" }, { $pull: { adherents: "5" } });
```

![Suppression d'un adhérent](./3_1.png)
![Suppression des activités associées](./3_2.png)
![Suppression des plans_nutrition associées](./3_3.png)
![Suppression des coachs associées](./3_4.png)

## 4. Ajout d'un objectif

```js
db.adherents.updateOne(
  { _id: "3" },
  {
    $push: {
      objectifs: {
        _id: new ObjectId(),
        type: "Distance",
        valeur_cible: 100,
        statut: "En cours",
        date_debut: new Date(),
      },
    },
  }
);
```

![Ajout d'un objectif](./4.png)

## 5. Ajout d'une activité

```js
db.activites.insertOne({
  utilisateur_id: "2",
  type: "Cyclisme",
  duree: 45,
  distance: 15,
  calories_brulees: 400,
  date: new Date(),
});
```

![Ajout d'une activité](./5.png)

## 6. Suppression des activités d'un adhérent

```js
db.activites.deleteMany({ utilisateur_id: "4" });
```

![Suppression des activités](./6.png)

## 7. Ajout d'un coach

```js
db.coachs.insertOne({
  nom: "Sarah Brown",
  specialite: "Fitness",
  telephone: "+33612345678",
  email: "sarah.brown@example.com",
  date_recrutement: new Date(),
});
```

![Ajout d'un coach](./7.png)

## 8. Association adhérent-coach

```js
// Association adhérent-coach
db.adherents.updateOne({ _id: "7" }, { $set: { coach_id: "2" } });
// Association coach-adhérent
db.coachs.updateOne({ _id: "2" }, { $addToSet: { adherents: "7" } });
```

![Association adhérent-coach](./8_1.png)
![Association coach-adhérent](./8_2.png)

## 9. Réassignation des adhérents

```js
// Réassignation des adhérents au coach
db.coachs.updateOne(
  { _id: "1" },
  {
    $addToSet: {
      adherents: { $each: db.coachs.findOne({ _id: "3" }).adherents },
    },
  }
);
// Réassignation des coach au adhérents
db.adherents.updateMany({ coach_id: "3" }, { $set: { coach_id: "1" } });
// Suppression coach
db.coachs.deleteOne({ _id: "3" });
```

![Réassignation des adhérents au coach](./9_1.png)
![Réassignation des coach au adhérents](./9_2.png)
![Suppression coach](./9_3.png)

## 10. Calcul des calories totales par adhérent

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$utilisateur_id",
      total_calories: { $sum: "$calories_brulees" },
    },
  },
]);
```

![Calcul des calories totales](./10.png)

## 11. Activité la plus fréquente

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$type",
      count: { $sum: 1 },
    },
  },
  {
    $sort: { count: -1 },
  },
  {
    $limit: 1,
  },
]);
```

![Activité la plus fréquente](./11.png)

## 12. Top 3 des adhérents les plus actifs (6 derniers mois)

```js
db.activites.aggregate([
  {
    $match: {
      date: {
        $gte: new Date(new Date().setMonth(new Date().getMonth() - 6)),
      },
    },
  },
  {
    $group: {
      _id: "$utilisateur_id",
      total_activites: { $sum: 1 },
    },
  },
  {
    $sort: { total_activites: -1 },
  },
  {
    $limit: 3,
  },
]);
```

![Top 3 des adhérents actifs](./12.png)

## 13. Distance totale par type d'activité

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$type",
      distance_totale: { $sum: "$distance" },
    },
  },
]);
```

![Distance totale par activité](./13.png)

## 14. Pourcentage d'objectifs atteints par adhérent

```js
// Premiere methode
db.adherents.aggregate([
  {
    $unwind: "$objectifs",
  },
  {
    $group: {
      _id: "$_id",
      total_objectifs: { $sum: 1 },
      objectifs_atteints: {
        $sum: {
          $cond: [{ $eq: ["$objectifs.statut", "Atteint"] }, 1, 0],
        },
      },
    },
  },
  {
    $project: {
      pourcentage: {
        $multiply: [
          { $divide: ["$objectifs_atteints", "$total_objectifs"] },
          100,
        ],
      },
    },
  },
]);
// Deusiéme methode
db.adherents.aggregate([
  {
    $project: {
      _id: 1,
      nom: 1,
      total_objectifs: { $size: "$objectifs" },
      objectifs_atteints: {
        $size: {
          $filter: {
            input: "$objectifs",
            as: "obj",
            cond: { $eq: ["$$obj.statut", "Atteint"] },
          },
        },
      },
    },
  },
  {
    $addFields: {
      pourcentage_atteint: {
        $cond: {
          if: { $gt: ["$total_objectifs", 0] },
          then: {
            $multiply: [
              { $divide: ["$objectifs_atteints", "$total_objectifs"] },
              100,
            ],
          },
          else: 0,
        },
      },
    },
  },
]);
```

![Pourcentage d'objectifs atteints](./14_1.png)
![Pourcentage d'objectifs atteints](./14_2.png)

## 15. Adhérents ayant atteint 100% des objectifs

```js
// Premiere methode
db.adherents.aggregate([
  {
    $unwind: "$objectifs",
  },
  {
    $group: {
      _id: "$_id",
      nom: { $first: "$nom" },
      total_objectifs: { $sum: 1 },
      objectifs_atteints: {
        $sum: {
          $cond: [{ $eq: ["$objectifs.statut", "Atteint"] }, 1, 0],
        },
      },
    },
  },
  {
    $match: {
      $expr: { $eq: ["$total_objectifs", "$objectifs_atteints"] },
    },
  },
]);
// Deusiéme methode
db.adherents.aggregate([
  {
    $project: {
      _id: 1,
      nom: 1,
      total_objectifs: { $size: { $ifNull: ["$objectifs", []] } },
      objectifs_atteints: {
        $size: {
          $filter: {
            input: { $ifNull: ["$objectifs", []] },
            as: "obj",
            cond: { $eq: ["$$obj.statut", "Atteint"] },
          },
        },
      },
    },
  },
  {
    $match: {
      $expr: { $eq: ["$total_objectifs", "$objectifs_atteints"] },
    },
  },
]);
```

![Adhérents 100% objectifs](./15_1.png)
![Adhérents 100% objectifs](./15_2.png)

## 16. Index pour la recherche des spécialités des coachs

```js
db.coachs.createIndex({ specialite: 1 }, { name: "ind1" });
```

![Index spécialités coachs](./16.png)

## 17. Calories brûlées pour un mois spécifique

```js
db.activites.aggregate([
  {
    $match: {
      utilisateur_id: "295",
      $expr: {
        $and: [
          {
            $gte: [
              { $dateFromString: { dateString: "$date" } },
              ISODate("2024-11-01T00:00:00.000Z"),
            ],
          },
          {
            $lt: [
              { $dateFromString: { dateString: "$date" } },
              ISODate("2024-12-01T00:00:00.000Z"),
            ],
          },
        ],
      },
    },
  },
  {
    $group: {
      _id: "$utilisateur_id",
      total_calories: { $sum: "$calories_brulees" },
    },
  },
]);
```

![Calories par mois](./17.png)

## 18. Moyenne des calories par type d'activité

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$type",
      moyenne_calories: { $avg: "$calories_brulees" },
    },
  },
]);
```

![Moyenne calories par activité](./18.png)

## 19. Adhérents ayant brûlé plus de 10 000 calories sur une période

```js
db.activites.aggregate([
  {
    $match: {
      date: { $type: "string" },
      $expr: {
        $and: [
          {
            $gte: [
              { $dateFromString: { dateString: "$date" } },
              ISODate("2020-01-01T00:00:00.000Z"),
            ],
          },
          {
            $lt: [
              { $dateFromString: { dateString: "$date" } },
              ISODate("2025-12-31T23:59:59.999Z"),
            ],
          },
        ],
      },
    },
  },
  {
    $group: {
      _id: "$utilisateur_id",
      total_calories: { $sum: "$calories_brulees" },
    },
  },
  {
    $match: {
      total_calories: { $gt: 10000 },
    },
  },
]);
```

![Adhérents +10000 calories](./19.png)

## 20. Activités groupées par type

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$type",
      activites: {
        $push: {
          date: "$date",
          duree: "$duree",
          distance: "$distance",
          calories: "$calories_brulees",
        },
      },
    },
  },
]);
```

![Activités par type](./20.png)

## 21. Adhérents avec au moins 3 objectifs atteints

```js
db.adherents.aggregate([
  {
    $unwind: "$objectifs",
  },
  {
    $match: {
      "objectifs.statut": "Atteint",
    },
  },
  {
    $group: {
      _id: "$_id",
      nom: { $first: "$nom" },
      objectifs_atteints: { $sum: 1 },
    },
  },
  {
    $match: {
      objectifs_atteints: { $gte: 3 },
    },
  },
]);
```

![Adhérents 3 objectifs](./21.png)

## 22. Pourcentage global d'objectifs atteints

```js
db.adherents.aggregate([
  {
    $unwind: "$objectifs",
  },
  {
    $group: {
      _id: null,
      total_objectifs: { $sum: 1 },
      objectifs_atteints: {
        $sum: {
          $cond: [{ $eq: ["$objectifs.statut", "Atteint"] }, 1, 0],
        },
      },
    },
  },
  {
    $project: {
      pourcentage: {
        $multiply: [
          { $divide: ["$objectifs_atteints", "$total_objectifs"] },
          100,
        ],
      },
    },
  },
]);
```

![Pourcentage global objectifs](./22.png)

## 23. Total des calories par type d'activité

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$type",
      total_calories: { $sum: "$calories_brulees" },
    },
  },
  {
    $sort: { total_calories: -1 },
  },
]);
```

![Calories par type](./23.png)

## 24. Type d'activité le plus populaire

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$type",
      count: { $sum: 1 },
    },
  },
  {
    $sort: { count: -1 },
  },
  {
    $limit: 1,
  },
]);
```

![Activité plus populaire](./24.png)

## 25. Total des calories par adhérent

```js
db.activites.aggregate([
  {
    $group: {
      _id: "$utilisateur_id",
      total_calories: { $sum: "$calories_brulees" },
    },
  },
  {
    $lookup: {
      from: "adherents",
      localField: "_id",
      foreignField: "_id",
      as: "adherent_info",
    },
  },
  {
    $project: {
      nom: { $arrayElemAt: ["$adherent_info.nom", 0] },
      total_calories: 1,
    },
  },
]);
```

![Total calories par adhérent](./25.png)

## 26. Recherche optimisée des activités d'un adhérent sur une période

```js
// Créer un index composé pour optimiser la recherche
db.activites.createIndex(
  {
    utilisateur_id: 1,
    date: 1,
  },
  { name: "ind1" }
);

// Requête pour trouver les activités
db.activites.find({
  utilisateur_id: "295",
  date: { $gte: "2020-11-01T00:00:00.000Z", $lte: "2024-11-30T23:59:59.999Z" },
});
```

![Création d'un index composé](./26_1.png)
![Recherche activités période](./26_2.png)

## 27. Recherche optimisée sur les emails des adhérents

```js
// Créer un index unique sur l'email
db.adherents.createIndex({ email: 1 }, { unique: true, name: "ind1" });

// Exemple 1 de recherche
db.adherents.find({
  email: { $regex: "@example.com$" },
});
// Exemple 2 de recherche
db.adherents.find({ email: { $regex: "aaron.english@example.com" } });
```

![Index emails adhérents](./27_1.png)
![Recherche 1 emails adhérents](./27_2.png)
![Recherche 2 email adhérent](./27_3.png)

## 28. Optimisation des recherches pour les coachs "Fitness"

```js
// Créer un index sur la spécialité
db.coachs.createIndex({ specialite: "text" }, { name: "ind2" });

// Recherche des coachs fitness
db.coachs.find({ $text: { $search: "Fitness" } });
```

![Index coachs fitness](./28_1.png)
![Recherche coachs fitness](./28_2.png)

## 29. Création des utilisateurs avec privilèges spécifiques

```js
// Création de l'administrateur
db.createUser({
  user: "admin",
  pwd: "admin",
  roles: [{ role: "root", db: "health-tracking" }],
});

// Création d'un coach
db.createUser({
  user: "coach",
  pwd: "coach",
  roles: [
    {
      role: "read",
      db: "health-tracking",
      collection: "adherents",
    },
    {
      role: "readWrite",
      db: "health-tracking",
      collection: "activites",
    },
  ],
});

// Création d'un adhérent
db.createUser({
  user: "adherent",
  pwd: "adherent",
  roles: [
    {
      role: "read",
      db: "health-tracking",
    },
    {
      role: "readWrite",
      db: "health-tracking",
      collection: "adherents",
    },
  ],
});
// Recherche tous les utilisateur
db.getUsers();
```

![Création utilisateurs admin](./29_1.png)
![Création utilisateurs coach](./29_2.png)
![Création utilisateurs adherent](./29_3.png)
![Recherche des utilisateur](./29_4.png)
