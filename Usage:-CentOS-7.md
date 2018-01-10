# **CentOS 7 Minimal**

*There are assumptions that you have the server installed/basic network config and command line access.*

**Note: in my yum commands I like the system to assume yes, just remove the `-y` if you want the system to prompt you.**

&nbsp;

## For Starters
Tools to help us get started

    sudo yum install epel-release wget vim screen make git -y

&nbsp;

## Dependencies (NodeJS for NPM, Elixir/Erlang and Redis)

    curl --sL https://rpm.nodesource.com/setup_6.x | bash -
    sudo yum install -y nodejs

&nbsp;

[Follow install guide here for erlang and elixir](http://www.jeramysingleton.com/install-erlang-and-elixir-on-centos-7-minimal/)

[Follow the install guide here for redis-server](http://sharadchhetri.com/2014/10/04/install-redis-server-centos-7-rhel-7/)

&nbsp;

## Update sources

    sudo yum update -y && yum upgrade -y

&nbsp;

## Download Magnetissimo
Clone Magnetissimo from Github and go to its folder

    git clone https://github.com/sergiotapia/magnetissimo.git
    cd magnetissimo

Get Magnetissimo's dependencies

    mix deps.get

&nbsp;
## Postgres Setup
Download the Postgres package

    sudo yum install postgresql-server postgresql-contrib -y

&nbsp;

[Follow this guide to set up Postgres](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-centos-7)

&nbsp;

Add the Postgres user and create the db

    useradd postgres
    su - postgres
    psql

In the Postgresql console run the following commands (And replace CHANGE_ME with a nice random password)

    CREATE USER torrent WITH PASSWORD 'CHANGE_ME';
    CREATE DATABASE torrent OWNER torrent;
    ALTER USER torrent CREATEDB;
    \q

Go back to the account we came from

    exit (alternatively ctrl-d on a blank line)

&nbsp;
## Edit Magnetissimo configs
In here open vim (or an editor of your choice) to change the configuration file

    vim ./config/dev.exs

On the bottom of the file you can see a cofiguration related to the database, change it like this:

    config :magnetissimo, Magnetissimo.Repo,
    adapter: Ecto.Adapters.Postgres,
    database: "torrent",
    username: "torrent",
    password: "CHANGE_ME",		# Obviously this needs to change to the password set above
    hostname: "localhost",
    pool_size: 10

When you're done type `:x or :wq`, to save changes and exit back to the shell.

## Final Details
Now its time to initialize the database used by Magnetissimo

    mix ecto.create
    mix ecto.migrate
    npm install

&nbsp;

Start Magnetissimo in its own seperate virtual screen so we can close our terminal with

    screen
    mix phoenix.server

You will get the output from the server in the terminal so use the screen commands below to go back to the main terminal.

If you want to get back to your main terminal, out of the screen, Keep control pressed while typing A and then D.

If you want to get back to Magnetissimo write "screen -r"

&nbsp;

## Possible Firewalld issues
If you get errors you may want to look at stopping firewalld

    systemctl stop firewalld
    systemctl disable firewalld		# only use if you don't want it to autostart on boot

&nbsp;

[A full config guide to firewalld is here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-7)

&nbsp;

I'm fairly sure the default zone for CentOS 7 Minimal is 'public', so if you just want to run a firewall and not configure it (bad!) use:

    firewall-cmd --permanent --zone=public --add-port=6379/tcp --add-port=4369/tcp --add-port=5432/tcp --add-port=4000/tcp
    firewall-cmd --reload
