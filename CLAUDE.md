# CLAUDE.md

Headless HTTP + WebSocket control daemon for Uniden BC125AT and SR30C
handheld scanners. Python 3.10+, FastAPI.

## Dev loop

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e .
pip install pytest pytest-asyncio pytest-cov ruff
pytest
```

CI gates (all must pass; see `.github/workflows/ci.yml`):

- `pytest --cov=bearpaw --cov-fail-under=30` on Python 3.10, 3.11, 3.12
- `ruff check src tests`
- `ruff format --check src tests`

Hardware-in-the-loop tests skip without a scanner attached (see
`TESTING.md`).

## Layout

- Package lives in `src/bearpaw/` (setuptools `package-dir = {"" = "src"}`).
- Entry point: `bearpaw = bearpaw.main:main`.
- Production deploy path is `packaging/systemd/bearpaw.service` +
  `scripts/install-linux.sh` (Debian-family/Pi): `scanner` system user,
  venv in `/opt/bearpaw/venv`, config at `/etc/bearpaw/config.yaml`.
  Keep the install script idempotent.

## Contract facts (easy to get wrong)

- **`/openapi.json` is the public contract.** Clients are generated
  from it (openapi-python-client, openapi-typescript). Don't casually
  rename endpoints, tags, or models. After API changes, regenerate the
  committed snapshot: `python scripts/generate_openapi.py` updates
  `docs/openapi.json`.
- **USB transport (pyusb) is the default and preferred path on the
  BC125AT** (VID `0x1965`, PID `0x0017`); serial (pyserial) is the
  explicit fallback (`transport: serial` in config). Default config is
  `transport: auto`.
- **The daemon does not stream audio.** Scanner audio is hardware
  passthrough from the headphone jack. Clients gate their own audio
  pipeline on squelch state over the WebSocket: a `scan_hit` event
  fires when the squelch opens, and `state_update` messages carry the
  `squelch_open` field. (The README calls this "the `squelch_open`
  event" — on the wire the event name is `scan_hit`.)
- Since v1.3/v1.4: status polling slows to 1 Hz when no live WS
  subscribers are listening; clients opt out of forcing fast polling
  with `{"type": "subscribe", ..., "live": false}`. Preserve the
  default `live: true` behavior — it's the pre-1.4 contract.

## Gotchas

- Linux needs `libusb-1.0` at runtime (`apt install libusb-1.0-0`);
  CI installs `libusb-1.0-0-dev`.
- Some Uniden scanners must be put into PC/IF mode manually before
  they accept commands.
- Startup/shutdown uses the FastAPI **lifespan** context (PR #11,
  `src/bearpaw/api.py`). Do not reintroduce deprecated `@app.on_event`
  handlers.

## Cross-repo

The BC125AT wire protocol is independently reimplemented in the Rust
`bearpaw` repo, which holds the audited wire captures
(`docs/wire_captures/`). Protocol questions resolve there — when a
reference doc and a capture disagree, **the captures win**.
