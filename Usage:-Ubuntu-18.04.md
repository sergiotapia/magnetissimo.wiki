While this guide was tested on Ubuntu 18.04, nothing prevents it from running on any Ubuntu.

First we install some dependencies for the project:  

    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
    wget https://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb && sudo dpkg -i erlang-solutions_1.0_all.deb

Then update our sources and download the required packages:

    sudo apt-get update
    sudo apt-get install postgresql nodejs esl-erlang elixir git screen inotify-tools

Clone the project locally:    

    git clone https://github.com/sergiotapia/magnetissimo.git
    cd magnetissimo

Install Magnetissimo's dependencies:  

    mix deps.get

Before we do anything else we want to setup the postgresql database and user. Login to the postgres user and create a database:

    su - postgres
    psql
**Note:** if you can't login to the postgres user, switch to root first with `sudo su`, and then try again. Remember you'll need to exit twice to go back to your user account later on.

In your Postgres CLI, run the following commands (make sure you update your password):    

    CREATE USER torrent WITH PASSWORD 'CHANGE_ME';
    CREATE DATABASE torrent OWNER torrent;
    ALTER USER torrent CREATEDB;
    \q

Go back to the account we came from by entering:

    exit

Open the Magnetissimo config/dev.exs file to edit it:

    nano ./apps/magnetissimo/config/dev.exs

Update the connection settings with your local settings:

    config :magnetissimo, Magnetissimo.Repo,
      adapter: Ecto.Adapters.Postgres,
      database: "torrent",
      username: "torrent",
      password: "CHANGE_ME",
      hostname: "localhost",
      port: 5432,
      pool_size: 10

Save your changes. In Nano, hit Ctrl+X, then Y to persist the changes.

Now create the database and set up the tables used:

    mix ecto.create
    mix ecto.migrate

Now the node_modules have to be installed:

    cd ./apps/magnetissimo_web/assets/
    npm install
**Note:** If you're running magnetissimo in an environment with very little ram, `npm install` might fail. Increase the amount of ram on your vm or container, and try again (1GB is a safe size).

When this is done start Magnetissimo in its own separate virtual screen so we can close our terminal with:

    screen
    mix phx.server

Magnetissimo should now be running on port 4000.

If you want to get back to your main terminal, out of the screen, Keep control pressed while typing A and then D.    
If you want to get back to Magnetissimo write "screen -r"