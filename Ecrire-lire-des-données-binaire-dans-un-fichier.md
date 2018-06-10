La classe InputStream sert de base à toutes les classes qui souhaitent lire des flux binaires. La classe 

Pour écrire ou lire des des données binaires dans une fichier, nous utilisons respectivement les classes FileOutPutStream ( [doc](https://docs.oracle.com/javase/7/docs/api/java/io/FileOutputStream.html)) et FileInputStream ([doc](https://docs.oracle.com/javase/7/docs/api/java/io/FileInputStream.html)).

## Lire dans un fichier
FileInputStream hérite de InputStream et est dédiée à la lecture des fichiers de données binaires. Toutefois, cette classe est assez rudimentaire et contient des méthodes de lectures basiques.
Il existe une autre classe avec des méthodes de lectures plus évoluées qui n'est pas spécifique aux fichiers mais pour tout type de flux binaire. Cette classe à un constructeur qui prend un objet de type FileInputStream en paramètre.

`FileInputStream fis=new FileInputStream("fichier.dat");`

Ici on attache un fichier à un l'objet _fis_

`DataInputStream dis=new DataInputStream(fis);`

Ici, on attache l'objet _dis_ au fichier par l'intermédiaire de _fis_. On bénéficie alors des méthodes de lectures plus évoluées de DataInputStream pour parcourir le fichier binaire.

> Si on souhaite écrire dans un fichier à l'aide d'un buffer il faut passer par une classe BufferedInputStream. Cette classe prend un FileInputStream en paramètre.C'est ce buffer qui sera passé en paramètre du DataInputStream
`new DataInputStream(new BufferedInputStream(new FileInputStream(dataFile)));`

L'objet _dis_ a maintenant la capacité de parcourir le fichier jusqu'à la fin. Cette fin est déterminée par la levée d'une exception EOFException. 

```
boolean isEOF=false;
while(!isEOF){
  try{
      //Lecture du fichier   
  }catch(EOFExcetpion eofex){
      isEOF=true;
   }
}
```

Dans le code ci-dessus on déclare une variable a false, tant que cette variable est fausse on essaye de lire le fichier, lorsque on sera à la fin du fichier il y aura le déclenchement de l'exception et la variable deviendra vraie, la boucle s'arrêtera et on aura finit de lire le fichier.
La lecture se fait avec les méthodes suivantes : 

| boolean | readBoolean() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| byte | readByte() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| char | readChar()| Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| double | readDouble()| Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| float | readFloat()| Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| void | readFully()| Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| void | readFully() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| int | readInt() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| long | readLong() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| short | readShort() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero .|
| int | 	readUnsignedByte() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| int | readUnsignedShort() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| String | readUTF() | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
| int | skipBytes(int n) | Reads one input byte and returns true if that byte is nonzero, false if that byte is zero. |
 
## Ecrire dans un fichier

Pour  réaliser ce type d'écriture, nous utilisons la classe FileWriter. la documentation se trouve [ici](https://docs.oracle.com/javase/10/docs/api/java/io/FileOutputStream.html)

La première étape est de créer une instance de cette classe : 

  `FileOutputStream fw=new FileOutputStream("fichier.txt");`

Cette classe a un constructeur déclaré comme ceci : 

`public FileOutputStream​(String name) throws FileNotFoundException`
Ce qui oblige d'ajouter un block try/catch dans l'instanciation de cette classe. En effet, lorsque nous faisons `new FileOutputStream("copy.png");` nous faisons appel au constructeur ci-dessus.

le code devient donc 

```
try{
FileOutputStream fos=new FileOutputStream("copy.png");
}
catch(IOExceptions ioex){
  ioex.printStacktrace();
}
```
La seconde étape consiste à insérer un tableau d'octet dans  cet objet. Ceci est rendu possible par l'appel à la méthode _write_ 

Exemple :  récupération des données binaires d'une image
```
  File f =new File("java.png");
  byte[] arrayByte = Files.readAllBytes(f.toPath());
```
Avec la méthode write sur l'objet arrayByte on fait une copie de l'image _java.png_
`fos.write(arrayByte);`

le code devient donc : 
```
FileOutputStream fos=null;
try{
 File f =new File("java.png");
  byte[] array = Files.readAllBytes(f.toPath());
  fos=new FileOutputStream("copy.png");
  fos.write(arrayByte);
}
catch(IOExceptions ioex){
  ioex.printStacktrace();
}finally{
  try {
    fos.close();
   } catch (IOException ex) {
        Logger.getLogger(Main.class.getName()).log(Level.SEVERE, null, ex);
   }
```