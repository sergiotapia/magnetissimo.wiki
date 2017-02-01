# Run it locally

To run Magnetissimo locally, you need to have Elixir and Postgresql installed.

If you're on Mac, installing Elixir and Postgresql is really simple:

```
$ brew update
$ brew install elixir
$ brew install postgres
```

You should now have Elixir and Postgres installed and running. Make sure Postgres is running (outside of the scope of this guide).

---

To start Magnetissimo locally:

  * Install dependencies with `mix deps.get`
  * Edit `dev.exs` and set your database username and password (see example below).
  * Create and migrate your database with `mix ecto.create && mix ecto.migrate`
  * Start Phoenix endpoint with `mix phoenix.server`
  * Now you can visit [`localhost:4000`](http://localhost:4000) from your browser.

```
# Configure your database inside config/dev.exs
config :magnetissimo, Magnetissimo.Repo,
  adapter: Ecto.Adapters.Postgres,
  database: "magnetissimo_dev",
  username: "CHANGEME",
  password: "CHANGEME",
  hostname: "localhost",
  port: 5432,
  pool_size: 50
```