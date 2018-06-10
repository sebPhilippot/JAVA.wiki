Pour écrire ou lire des des données binaires dans une fichier, nous utilisons respectivement les classes FileOutPutStream ( [doc](https://docs.oracle.com/javase/7/docs/api/java/io/FileOutputStream.html)) et FileInputStream ([doc](https://docs.oracle.com/javase/7/docs/api/java/io/FileInputStream.html)).

## Ecrire dans un fichier

Pour  réaliser ce type d'écriture, nous utilisons la classe FileWriter. la documentation se trouve [ici](https://docs.oracle.com/javase/tutorial/essential/io/charstreams.html)

La première étape est de créer une instance de cette classe : 

  `FileWriter fw=new FileWriter("fichier.txt");`

Cette classe a un constructeur déclaré comme ceci : 

`public FileWriter(String string) throws IOException`
Ce qui oblige d'ajouter un block try/catch dans l'instanciation de cette classe. En effet, lorsque nous faisons `new FileWriter("fichier.txt");` nous faisons appel au constructeur ci-dessus.

le code devient donc 

```
try{
FileWriter fw=new FileWriter("fichier.txt");
}
catch(IOExceptions ioex){
  ioex.printStacktrace();
}
```
La seconde étape consiste à insérer des caractères dans  cet objet : 

`fw.write('a');`

le code devient donc : 
```
try{
FileWriter fw=new FileWriter("fichier.txt");
fw.write('a');
}
catch(IOExceptions ioex){
  ioex.printStacktrace();
}
```