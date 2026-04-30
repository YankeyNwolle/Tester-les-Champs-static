#  Projet Java : Compteurs Static vs Non-Static

##  Objectif du projet

Ce projet a pour but de démontrer la différence entre une variable **statique (static)** et une variable **non statique (instance)** en Java, à travers une classe simple appelée `Personne`.

---

## 📂 Structure du projet

Le projet contient :

* Une classe `Personne`
* Une classe contenant la méthode `main` pour tester le comportement

---

## ⚙️ Description du fonctionnement

### 🔹 Classe `Personne`

La classe contient deux types de compteurs :

* `nbInstances` (static) : partagé par toutes les instances
* `nbLocal` (non static) : propre à chaque instance

### 🔹 Constructeur

À chaque création d’objet :

* `nbInstances` est incrémenté → compte total des objets créés
* `nbLocal` est incrémenté → compteur propre à l'objet


### 2. Exécuter le programme

```bash
java Main
```

---

## ✅ Vérification

Assurez-vous que :

* Le projet compile sans erreur
* Le résultat affiché correspond à `(1,4)`

---

## 📌 Conclusion

Ce projet permet de comprendre :

* La portée des variables `static`
* La différence entre données globales et spécifiques à une instance

---

## 🔗 Lien du projet Github

👉 Ajoutez ici le lien de votre dépôt Github après publication :

```
https://github.com/votre-username/nom-du-projet
```

---

## ✍️ Auteur

* Nom : Yankey N'wollé Ange Christian
* Projet réalisé dans le cadre d’un exercice de programmation Java
