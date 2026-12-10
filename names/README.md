# Quiz Me ♥ – names edition

Short link: https://is.gd/quizme  (redirects to https://lydiard65-sys.github.io/q/)
Same quiz also at: https://lydiard65-sys.github.io/quiz/names/   (old link-passing version still at /quiz/)

Both copies (repo lydiard65-sys/q at its root, and lydiard65-sys/quiz in names/) are kept identical.
The share text / Instagram fallback share text always uses the short link (SHARE_URL at the top of app.js).

Source files: index.html, app.js, bank.js = 177-question bank, nostr.js = bundled nostr-tools signer.

## Pairing
Each person types their own name + partner's name. Names are trimmed, spaces collapsed, lower-cased and sorted, then
PBKDF2-SHA256 (150k rounds) turns them into a shared signing key + AES-GCM key. Same two names on two phones -> same pair.

## Storage (no account, no API key)
Small AES-GCM-encrypted records (kind 30078 events) on free public Nostr relays. Live subscriptions, so the other phone
updates within seconds.

## Instagram
1080x1920 story image drawn on a canvas. navigator.share({files}) when supported; otherwise a sheet with Save image +
share/copy the text (which includes the short link).
