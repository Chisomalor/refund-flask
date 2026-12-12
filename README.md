# Linux Flask — In-store refund check

Checks the customer before a cash refund over a limit. Built for Linux Flask in Python.

Till staff capture a face and match it to the loyalty photo for refunds above the threshold.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Lift whatever's useful here into your own project.
