# Windows Python — Bidder verification

Checks registered bidders before they can place a bid. Written in Python, targeting Windows Python.

Each bidder verifies once at registration; the paddle only goes live after a pass.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## See also

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Only tested on the hardware I had around, so your mileage may vary.
