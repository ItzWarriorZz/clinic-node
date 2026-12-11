# Node liveness: Clinic patient ID

Matches a patient to their record at the front desk of a clinic. This is the Node liveness version, written in JavaScript.

Front desk capture, one lookup, and the record opens on a match.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Things to know

There is no auth on this endpoint. Put it behind something before you expose it.

Not production code. Review the thresholds before you ship anything.
