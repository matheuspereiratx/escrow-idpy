# escrow signer check for ID reader Python

Verifies signers before releasing escrow documents. Built for ID reader Python in Python.

A live selfie during the session is matched to the ID uploaded earlier, then docs unlock.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Lift whatever's useful here into your own project.
