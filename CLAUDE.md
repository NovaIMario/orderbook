# Order Book Lab: notes for Claude

A C++20 matching engine for limit orders, and a market simulation in the browser. Live: https://novaimario.github.io/orderbook/

## Commands
| Do | Command |
|---|---|
| build | `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j` |
| test the web part | `cd web && node --test` |
| run the web part | `cd web && python -m http.server 8000` |

## Where to start reading
- `include/ob/order_book.hpp`: the engine. `tests/`, `bench/`: its checks and speed. `web/`: the page.

## Going live
Push to `main`: GitHub Actions runs the tests, then publishes the site to GitHub Pages. Only `web/` is published.

## Watch out
- Speed numbers depend on the computer: always say which one.
- The engine is compared with a simple slow version: keep that test when you optimise.
- Keep the numbers in `README.md` true: measure again when you change what they describe.
- Never commit keys, passwords or `.env` files.
