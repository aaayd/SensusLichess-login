# SensusLichess-login

The page that logs the Chess app for Volvo Sensus head units in to [Lichess](https://lichess.org) without typing in the car.

1. The app makes a secret, keeps it, and shows a QR code with this page's address, the secret's SHA-256 (PKCE) and the name of a random mailbox.
2. The page sends the phone to Lichess, where you log in and allow the app.
3. Lichess sends the phone back here with a one-time code. The page puts it into the mailbox at [ntfy.sh](https://ntfy.sh).
4. The app fetches it and exchanges it, together with its secret, for its access at Lichess.

The page never sees a password or the access itself. The one-time code is worth nothing without the secret in the car.
Nothing is stored here. ntfy.sh keeps the message for some hours. To end the app's access, remove it in your preferences at Lichess.

Not made or endorsed by Lichess or Volvo.
