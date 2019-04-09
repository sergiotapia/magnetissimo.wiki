# Run it locally

To run Magnetissimo locally, you need to have Elixir and Postgresql installed.

### Elixir

If you're on Mac, installing Elixir and Postgresql is really simple:

```
$ brew update
$ brew install elixir
$ brew install postgres
```

Otherwise, on Debian/Ubuntu, use the Erlang Solutions packages, they are up-to-date.
If you use another distribution, you could take a look at [kiex](https://github.com/taylor/kiex).
### PostgreSQL

Magnetissimo makes use of the PostgreSQL database engine.  
In development environment, `magnetissimo` uses the postgres/postgres login & password.
Run this is a `psql` prompt:

```SQL
CREATE USER postgres;
ALTER USER postgres PASSWORD 'postgres';
ALTER USER postgres WITH SUPERUSER;
```

Then fetch the configuration file with this command: `psql -U postgres -c "SHOW hba_file"`  
Then edit it so it looks like that:

```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
```

### Magnetissimo

To start Magnetissimo locally:

  * Install dependencies with `mix deps.get`
  * Create and migrate your database with `cd apps/magnetissimo && mix ecto.setup`
  * Install the webapp dependencies with `cd apps/magnetissimo_web/assets && npm i`
  * Start Phoenix endpoint with `iex -S mix phx.server`
  * Now you can visit [`localhost:4000`](http://localhost:4000) from your browser.

### Optional : Sentry.io integration

If you wish to enable Sentry integration, uncomment the last line of `config/dev.exs`, and create a `config/dev.secret.exs` file in which you'll insert:

```Elixir
use Mix.Config

config :sentry,
  dsn: "https://secret@sentry.io/xxxx",
  environment_name: :dev,
  enable_source_code_context: true,
  root_source_code_path: File.cwd!,
  tags: %{
    env: "development"
  },
  included_environments: [:dev]

```