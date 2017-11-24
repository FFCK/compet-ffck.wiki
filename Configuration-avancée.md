### Choix de la base de donnée
Il est possible d'utiliser une autre base de données que le MySQL installée par défaut avec Wamp.
Pour cela, il faut définir une ou des bases de données, sous la balise database, dans le fichier de configuration competFFCK.xml (par défaut dans C:\competFFCK).
Par exemple : 

    <?xml version="1.0" encoding="UTF-8"?>
    <!-- parametre généraux du logiciel competFFCK -->
    <main>
      <database name="mysql-localhost">
        <mysql-localhost engine="mysql" server="localhost" db="base_ffck" user="root" pwd=""/>
        <mysql-client engine="mysql" server="192.168.20.1" db="base_ffck" user="root" pwd="ThePassword"/>
        <sqlite engine="sqlite" db="./database/base_ffck.db3"/>
      </database>
    </main>

Lorsque plusieurs BDD sont définies, une fenêtre de sélection apparaîtra au lancement de CompetFFCK, permettant de choisir la base à utiliser.

Dans cet exemple, on définit 3 bases : 
- la base MySQL de Wamp dans la balise `mysql-localhost`
- une base MySQL distante dans la balise `mysql-client`, qui est accessible à l'adresse `192.168.20.1`, avec l'utilisateur `root` et le mot de passe `ThePassword`
- une base SQLite locale dans la balise `sqlite`

A noter que la valeur de la propriété `name` de la balise `database` définit le nom de la base à utiliser par défaut.