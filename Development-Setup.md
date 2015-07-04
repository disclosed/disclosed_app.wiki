Clone the repo

Create your own `database.yml` from `config/database.example.yml`.

    cp config/database.example.yml config/database.yml
    # edit file with your own postgres info.

Create the database.

    bin/rake db:create

Download the latest contract data backup into the `tmp` folder

    wget http://disclosed.s3.amazonaws.com/2014-12-24_disclosed_backup.sql tmp

Load dump of contract data.

    bin/rake db:data:load

Run migrations. The schema dump you just loaded might be out of date with the latest schema.

    bin/rake db:migrate

