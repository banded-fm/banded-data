# Contributing to banded-data

Contributions are welcome: new sources, better parsing and matching, fixes and
docs. For anything big (a new source in particular), open an issue first so we
can agree on the approach, including whether the source's terms allow it.

## Getting started

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[r2,dev]'
.venv/bin/pytest
```

The tests are offline and need no keys. To run the crawler itself, copy
`.env.example` to `.env` and add your own keys (see the README's Setup
section). [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) explains the data
model, how openers are inferred and how refetching is avoided.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Follow the rules in [`CLAUDE.md`](CLAUDE.md): sources add claims through
   `ledger.add_claim`, register their work in `crawl_state`, record usage, and
   respect each source's rate limit and daily cap; keep SQL portable.
3. A new parser gets a fixture in `tests/fixtures/`, and its README says
   whether the fixture was captured or hand-written.
4. Run `.venv/bin/pytest`. If you changed a source, say so in the pull
   request: it also needs a `concertdb smoke-test` run against the live site.
5. Keep the README and `docs/ARCHITECTURE.md` accurate when your change affects
   what they describe.
6. Never commit `data/` or `.env`.
7. Open a pull request into `main`.

## Contributor License Agreement

On your first pull request, the CLA Assistant bot asks you to sign the
[Banded Contributor License Agreement](https://github.com/banded-fm/banded/blob/main/CLA.md),
the same agreement as for [Banded](https://github.com/banded-fm/banded): sign
it once and it covers both. It takes one click. You keep the copyright in your
work; the agreement lets the project's owner license and use contributions,
including commercially and under a different license in the future. Pull
requests can be merged only once it's signed.

## License

banded-data is licensed under the [Functional Source License, Version 1.1, MIT
Future License](LICENSE.md) (FSL-1.1-MIT), like Banded. See the README's
License section, including what it says about the data.
