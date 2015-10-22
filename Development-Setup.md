Clone the repo

Create your own `database.yml` from `config/database.example.yml`.

    cp config/database.example.yml config/database.yml
    # edit file with your own postgres info.

Create the database.

    bin/rake db:create
    bin/rake db:schema:load

Download the latest contract data backup into the `tmp` folder

    wget http://www.disclosed.ca/2015-10-22_disclosed_backup.sql tmp

Load dump of contract data.

    bin/rake db:data:load

