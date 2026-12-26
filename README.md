# SensusLichess-login

The page that logs the Chess app for Volvo Sensus head units in to [Lichess](https://lichess.org) without typing in the car.

1. The app makes a secret, keeps it, and shows a QR code with this page's address, the secret's SHA-256 (PKCE) and a random name.
2. The page sends the phone to Lichess, where you log in and allow the app.
3. Lichess sends the phone back here with a one-time code. The page passes it on under that name through [ppng.io](https://ppng.io), a public [Piping Server](https://github.com/nwtgck/piping-server).
4. The app receives it and exchanges it, together with its secret, for its access at Lichess.

The page never sees a password or the access itself. The one-time code is worth nothing without the secret in the car.
Nothing is stored, here or at ppng.io. To end the app's access, remove it in your preferences at Lichess.

Not made or endorsed by Lichess or Volvo.
