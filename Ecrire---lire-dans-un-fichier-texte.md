La documentation générale pour les entrées/Sorties est [ici](https://docs.oracle.com/javase/tutorial/essential/io/streams.html)

## Ecriture caractère par caractère dans un fichier texte

Pour  réaliser ce type d'écriture, nous utilisons la classe FileWriter. la documentation se trouve [ici](https://docs.oracle.com/javase/tutorial/essential/io/charstreams.html)

La première étapes est de créer une instance de cette classe : 

  `FileWriter fw=new FileWriter("fichier.txt");`

Cette classe a un constructeur déclaré comme ceci : 

`public FileWriter(String string) throws IOException`
Ce qui oblige d'ajouter un block try/catch dans l'instanciation de cette classe. En effet, lorsque nous faisons `new FileWriter("fichier.txt");``nous faisons appel au constructeur ci-dessous.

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

La troisième étape consiste à libérer la ressource. La documentation ([ici](https://docs.oracle.com/javase/tutorial/essential/io/bytestreams.html) insiste bien sur l'importance de libérer les ressources. Elle préconise de le faire dans un bloc Finally.

La code complet devient 

```
FileWriter fw
try{
fw=new FileWriter("fichier.txt");
fw.write('a');
}
catch(IOExceptions ioex){
  ioex.printStacktrace();
}finally {
    fw.close();
}
```

# Lecture dans un fichier texte caractère par caractère
Pour  réaliser ce type d'écriture, nous utilisons la classe FileReader. la documentation se trouve [ici](https://docs.oracle.com/javase/tutorial/essential/io/charstreams.html)

La première étapes est de créer une instance de cette classe : 

  `FileReader fr=new FileReader("fichier.txt");`

Cette classe a un constructeur déclaré comme ceci : 

`public FileWriter(String string) throws IOException`
Ce qui oblige d'ajouter un block try/catch dans l'instanciation de cette classe. En effet, lorsque nous faisons `new FileWriter("fichier.txt");``nous faisons appel au constructeur ci-dessous.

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

La troisième étape consiste à libérer la ressource. La documentation ([ici](https://docs.oracle.com/javase/tutorial/essential/io/bytestreams.html) insiste bien sur l'importance de libérer les ressources. Elle préconise de le faire dans un bloc Finally.

La code complet devient 

```
 FileReader fr=new FileReader("fichier.txt");
 int c=fr.read();
            
 while(c!=-1){
    System.out.println((char) c);
    c=fr.read();
 }finally {
    fr.close();
}
```