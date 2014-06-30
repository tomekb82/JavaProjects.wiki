- checkout/update:

    `svn co http://svn.server.com/svn/project_repo`

   ` svn update`

- podstawowe komenty (statusy)

    `svn info`

   ` svn status`

    `svn log`

- dodawanie wszystkich plików w katalogu

    `svn add pliki`

    `svn add --force ./*`

 - komitowanie

    `svn commit -m'komentarz' pliki`

    `svn commit -m "opis komitu" `

 - przeglądanie różnic:

    `svn diff`

- wyświetl zmienione pliki:

    `svn st | grep ^M`

 - rozwiązywanie konfliktów

    `svn resolve --accept=working README`

