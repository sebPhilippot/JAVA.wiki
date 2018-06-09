Il est souvent plus fréquent de lire un fichier properties.

Il s'agit d'un fichier de propriétés. Chaque propriété est Un fichier Properties est de la forme

clé=valeur

> Exemple : 
> 
> nom=PHILIPPOT
>
> prenom=Sébastien

Java propose une classe Properties dont la documentation est [ici](https://docs.oracle.com/javase/7/docs/api/java/util/Properties.html) qui représente l'ensemble des propriétés décrites dans ce fichier.

```
Properties properties = new Properties();
properties.load(new FileInputStream("fichier.properties"));
```

La signature de la méthode load() est la suivante `public void load(InputStream inStream) throws IOException` ce qui signifie qu'il soit propager l'exception IOException, soit placer l'appel à cet méthode dans un bloc try/catch.
