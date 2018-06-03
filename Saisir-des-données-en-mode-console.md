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
| double     | nextDouble() | Permet de renvoyer la prochaine valeur de type double séparé par un espace|
| int     | nextInt() | Permet de renvoyer la prochaine valeur de type int séparé par un espace|
| boolean     | nextBoolean() | Permet de renvoyer la prochaine valeur de type booléen séparé par un espace|
| float     | nextFloat() | Permet de renvoyer la prochaine valeur de type float séparé par un espace|
| String     | nextLine() | Permet de renvoyer la prochaine ligne|

 Exemple avec une chaîne de caractère ( une ligne entière) attendue:

> Scanner sc = new Scanner(System.in);
> String s = sc.nextLine();

> Dans cet exemple, si l'utilisateur saisit "Philippot Sébastien" la méthode NextLine renverra la totalité de la saisie même s'il y a des espaces.

Exemple avec une chaîne de caractère (plusieurs champs séparés par des espaces) attendue:

> ```
> System.out.println("Entrer votre nom et votre prénom)
> Scanner sc = new Scanner(System.in);
> String nom = sc.next();
> String prenom = sc.next();
> ```

> L'utilisateur saisi "Philippot Sébastien" la méthode next() va prendre le premier champ "Philippot" et le ranger dans la variable "nom"
> Lors du second appel à cette méthode, elle va sélectionner le second champ "Sébastien" et le ranger dans la variable "prenom".  

