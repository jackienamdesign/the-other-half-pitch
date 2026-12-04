# The Other Half: pitch deck

A cinematic pitch deck for **The Other Half**, a photobooth for MoMA's lobby that matches your pose to a work on view and prints your half as a receipt. Made for the MoMA × Anthropic sprint, December 2026.

## Presenting with synced notes

1. Open the deck (`index.html`) in Chrome on the laptop that drives the projector.
2. Press **P** (or the Presenter button bottom right). The speaker notes open in a second window.
3. Drag the deck window onto the projector and press **F** for full screen.
4. Keep the notes window on the laptop screen. Arrow keys, space, or a clicker work in either window, and both stay on the same slide and beat. The timer starts on the first click and counts to 3:00.

Both windows must be in the same browser on the same computer (they talk over a BroadcastChannel). If pop-ups are blocked, open `presenter.html` in a new window by hand.

Other keys in the deck: **N** shows notes on the deck itself, **T** shows the timer, **R** restarts.

## Phone remote (works across devices)

1. On the laptop, open the live site and press **M** (or the Remote button). A QR code appears.
2. Scan it with your phone. The phone shows your notes, the timer, and big Back / Next buttons.
3. Tap Next on the phone and the deck moves. If someone uses the laptop keys, the phone follows.

Phone and laptop can be on different networks. They talk through ntfy.sh, a free public relay, using a random room code. Keep a clicker or the laptop keys as a backup.

## Running it locally

Any static server works, for example `python3 -m http.server` in this folder, then open http://localhost:8000.
