# Windows Python: Wallet face login

Signs a user into a mobile wallet with a live face check. This is the Windows Python version, written in Python.

Used for login and small payments. Big transfers ask for a second check.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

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

Fixes and questions are welcome. Open an issue if something breaks.
