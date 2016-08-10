# Run it locally

You need a few things locally for the project to run:

  * Elixir (At least version 1.3)
  * Erlang
  * PostgreSQL
  * Redis
  * Node

To start Magnetissimo locally:

  * Install dependencies with `mix deps.get`
  * Edit `dev.exs` and set your database username and password (see example below).
  * Create and migrate your database with `mix ecto.create && mix ecto.migrate`
  * Install Node.js dependencies with `npm install`
  * Start Phoenix endpoint with `mix phoenix.server`
  * Now you can visit [`localhost:4000`](http://localhost:4000) from your browser.

```
# Configure your database - dev.exs
config :magnetissimo, Magnetissimo.Repo,
  adapter: Ecto.Adapters.Postgres,
  database: "magnetissimo_dev",
  hostname: "localhost",
  pool_size: 10

# Configure your redis - config/config.exs
config :exq,
  host: System.get_env("REDIS_HOST") || "127.0.0.1",
  port: String.to_integer(System.get_env("REDIS_PORT") || "6379"),
  username: "admin",
  password: "admin",
  namespace: "exq",
  queues: [
    {"thepiratebay", 15},
    {"demonoid", 15}, 
    {"isohunt", 15},
    {"limetorrents", 15},
    {"torrentdownloads", 15}
  ]
```