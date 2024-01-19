You'll learn how to run Magnetssimo locally for development.

Magnetissimo runs on Elixir and Phoenix Framework. We save all torrent information to a local
SQLite file. The project is extremely easy to run locally, no strange onboarding necessary.

# Linux Ubuntu / Mint

We use the `.tool-versions` files and asdf to install the right language versions.

Run `asdf install`.

Run `mix deps.get`.

Run `mix ecto.reset`.

Run `iex -S mix phx.server`.

You can now access Magnetissimo at https://localhost:4000

# Mac

We use the `.tool-versions` files and asdf to install the right language versions.

Run `asdf install`.

Run `mix deps.get`.

Run `mix ecto.reset`.

Run `iex -S mix phx.server`.

You can now access Magnetissimo at https://localhost:4000

# Windows

`Help needed to write this part`.