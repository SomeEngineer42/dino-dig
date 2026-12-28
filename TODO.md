# After the first family game

- [ ] Play it on the real Board, then run `./play-log.py` and see where people got stuck.
- [ ] Adjust the numbers at the top of `game/game.js`.

# Before publishing

- [ ] **Record the 13 spoken lines with real people.** The game uses a computer voice for now.
- [ ] Get an OK from everyone whose voice is used. A published game is public, so decide first whether the kids' voices should be in it.
- [ ] Listen to every line on the Board, with the game's other sounds.
- [ ] Play a full family game with the recorded voices.

## How to record

1. Record each line as its own file, on a phone, in a quiet room. Leave a short pause before and after. Silence is trimmed and loudness evened out for you.
2. Name each file after the line, such as `setup.m4a`, and put it in `voice/family/`. Phone formats (m4a, mp3, wav, ogg) all work. That folder is committed with the game, so leave a recording out if you don't want it on GitHub.
3. Run `./make-voice.sh`. It uses your recordings and keeps the computer voice for any line you haven't done, so you can do a few at a time. It also lists what's left.
4. Run `./pack-for-board.sh`, then install the game again (see README).

To change what a line says, just say something different. Keep it short, because the game waits for one line to finish before the next.

| Done | File name | Say | When |
|---|---|---|---|
| [ ] | `setup` | Pick a robot or a spaceship, and put it on your spot! | Setup screen |
| [ ] | `which` | Which piece is that? Tap the picture. | A piece the game doesn't know |
| [ ] | `ready` | Everybody's ready! Press play. | All pieces are down |
| [ ] | `start` | Dinosaur bones! Dig, dig, dig! | The round begins |
| [ ] | `end` | Good digging, everybody! | The round is over |
| [ ] | `bring` | You found a bone! Bring it to the big stone. | First bone picked up |
| [ ] | `turn` | Turn it until it fits. | Level 3: a bone needs turning |
| [ ] | `hello` | You built a dinosaur! Give it a pat! | The first dinosaur wakes up |
| [ ] | `quake` | Whoa! The ground is shaking! More bones to find! | The second dinosaur is buried |
| [ ] | `mole` | Hello! Mole is here to help. | The mole starts helping |
| [ ] | `rock` | A big rock! Everybody bang on it! | The big rock appears |
| [ ] | `skull` | The head! Bring it to the stone. | The rock breaks open |
| [ ] | `awake` | It's alive! Pat the dinosaur! | The second dinosaur wakes up |
