# Pearl Agenda

Pearl Agenda is a workflow helper built in Rust that keeps a list of Inventory Log in a JSON Lines Store file and finds them with Priority Sorter. It opens in a browser window, also works from the terminal, has no dependencies and is covered by tests.

**Works on:** Windows, macOS and Linux. **Edition:** Rust, browser window.

## What it does

| Part | Choice | What it does |
| --- | --- | --- |
| Tracks | Inventory Log | Local item quantity and location catalog |
| Storage | JSON Lines Store | Human-readable local file with one JSON object per line (`data/items.jsonl`) |
| Search | Priority Sorter | Rank entries by urgency or count |
| Theme | Forest Calm | Accent colour #2CCC87 |

## Use

You need [Rust](https://rustup.rs). Then, in this folder:

```bash
cargo run --release
```

Your browser opens the window: type an entry and press Enter, search with the box, delete with the
button. If the browser does not open, copy the address printed in the terminal. Press `Ctrl+C` in
the terminal to quit. The window only listens on `127.0.0.1` and every request needs a random token
that is part of the printed address.

For the terminal, the same list is available as commands:

```bash
cargo run --release -- add "first entry" --tag demo
cargo run --release -- list
cargo run --release -- query demo
cargo run --release -- remove 1
```

Pass `--data FILE` or set `PEARL_AGENDA_DATA` to keep the list somewhere else.
Run `cargo run --release -- --help` for every option.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## License

MIT, see [LICENSE](LICENSE).
