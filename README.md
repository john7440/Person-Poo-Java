# Person-Poo-Java

Exercice de programmation orientée objet en Java. Une personne peut avoir une ville de naissance, représentée par un objet `City`.

## Démonstration

[`TestPerson`](src/fr/ex/poo2/TestPerson.java) crée une liste d’exemples, affiche toutes les personnes, puis celles dont la ville de naissance est en France. Le filtre ignore la casse et les personnes sans ville de naissance.

- [`Person.java`](src/fr/ex/poo2/Person.java) : identité, âge, adresse et ville de naissance.
- [`City.java`](src/fr/ex/poo2/City.java) : nom, pays et population.

Depuis la racine du dépôt, avec un JDK installé :

```bash
javac -encoding UTF-8 -d out src/fr/ex/poo2/*.java
java -cp out fr.ex.poo2.TestPerson
```

Aucune dépendance externe. Malgré son nom, `TestPerson` est une démonstration en console, pas un test JUnit.
