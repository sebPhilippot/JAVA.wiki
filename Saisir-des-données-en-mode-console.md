Pour demander la saisie à l'utilisateur on utilise la classe Scanner dont la documentation se trouve [ici](https://docs.oracle.com/javase/9/docs/api/java/util/Scanner.html).

Cette classe permet de découper du texte selon un délimiteur. Par défaut ce délimiteur est le caractère 'espace'.

En faisant l'exemple donné dans la documentation ci-dessus : 

```
Scanner sc = new Scanner(System.in);
int i = sc.nextInt();
```
On demande a l'utilisateur de saisir un entier et on 'range' cette valeur dans la variable i. Le type de la valeur reçue est déterminée par la méthode Next donné dans la documentation ci-dessus.

| Valeur de retour  | Méthodes      | Descriptions |
| -------------     | ------------- |-------------|
| String            | next()        |Permet de renvoyer le prochain mot séparé par un espace |
| Content Cell      | Content Cell  | |


Exemple avec une chaîne de caractère attendue:
```
Scanner sc = new Scanner(System.in);
String s = sc.nextLine();
```

