I haven't written this guide, credit goes to [/u/smiba](https://www.reddit.com/r/torrents/comments/4w8d3y/magnetissimo_web_application_that_indexes_all/d667pnb).

---

Just a small tutorial for everyone installing this on Debian 7    
I ran this on a clean Debian 7 installation but I don't see why it wouldn't work on a full installation or an installation running other things. 

First off lets get our dependencies (NodeJS for NPM and Elixir)    

    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
    wget https://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb && sudo dpkg -i erlang-solutions_1.0_all.deb

Then update our sources and download the required packages    

    sudo apt-get update
    sudo apt-get install postgresql redis-server nodejs esl-erlang elixir git screen

When this is done lets clone Magnetissimo from Github and go to its folder     

    git clone https://github.com/sergiotapia/magnetissimo.git
    cd magnetissimo

Lets get Magnetissimo's dependencies    

    mix deps.get

Before we do anything else we want to setup the postgresql database and user    
Login to the postgres user and create a database    

    su - postgres
    psql

In the Postgresql console run the following commands (And replace Change_me with a nice random password)    

    CREATE USER torrent WITH PASSWORD 'CHANGE_ME';
    CREATE DATABASE torrent OWNER torrent;
    ALTER USER torrent CREATEDB;
    \q

Go back to the account we came from by pressing

    exit

In here open nano (or a editor of your choice) to change the configuration file

    nano ./config/dev.exs

On the bottom of the file you can see a cofiguration related to the database, change it like this:

    config :magnetissimo, Magnetissimo.Repo,
    adapter: Ecto.Adapters.Postgres,
    database: "torrent",
    username: "torrent",
    password: "CHANGE_ME",
    hostname: "localhost",
    pool_size: 10

When you're done Press Ctrl+X, and then press Y and as last enter to save changes and exit back to the shell.

Now its time to initialize the database used by Magnetissimo    

    mix ecto.create
    mix ecto.migrate

Lets not forget:

    cd assets
    npm install
    ./node_modules/brunch/bin/brunch build

When this is done start Magnetissimo in its own seperate virtual screen so we can close our terminal with

    screen
    mix phx.server

If you want to get back to your main terminal, out of the screen, Keep control pressed while typing A and then D.    
If you want to get back to Magnetissimo write "screen -r"