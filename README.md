# Seamrippers

Eight plush games in one, drawn in 3D in the browser at up to 4K. Teddy bears, a fox, a penguin, a frog and the rest of the toy chest go skateboarding, snowboarding and racing down the street.

![Through a hoop in the old market](pictures/shot51.jpg)

| | Game | What you do |
| --- | --- | --- |
| 1 | **Seamrippers** | Skate nine places around the house after bedtime |
| 2 | **Lost Luggage** | Skate home from lost property, with a shop, a plush maker and a room builder |
| 3 | **Sleepwalking** | Skate eight dreams that change under you |
| 4 | **Hung Out to Dry** | Skate through real weather, from the washing line to the airing cupboard |
| 5 | **Fresh Fluff** | Snowboard down six slopes against the clock |
| 6 | **Cold Paws** | Race seven rivals on an eight-round winter tour, with big jumps and half pipes |
| 7 | **Peak Season** | Ride five mountains, each with a six-event tournament |
| 8 | **Loose Wheels** | Race downhill through six streets on skateboards, roller skates and scooters |

![Zip grinds the kitchen sink](pictures/shot3.jpg)
![Past the ice castle on The Pincushion](pictures/shot46.jpg)
![Down to the sea on Harbour hill](pictures/shot49.jpg)

## Play it

It is a plain web page with nothing to build or install. To play it from GitHub, open **Settings**, then **Pages**, choose **Deploy from a branch**, pick **main** and **/ (root)**, and save. A minute or two later it is at `https://jorj1989e.github.io/seamrippers/`.

To play it from a folder on your computer, start any small web server in that folder, because browsers will not load the game's files straight from disk:

```
python3 -m http.server
```

Then open `http://localhost:8000`.

## Controls

| | Controller | Keyboard | Touch |
| --- | --- | --- | --- |
| Steer | Left stick or D-pad | W A S D or arrows | Left thumb |
| Jump | A | Space | Ollie |
| Flip trick, or a burst of speed on the ground | X | J | Flip |
| Grab, or a shove on the ground | B | K | Grab |
| Grind | Y | L | Grind |
| Spin | LB and RB | Q and E | Spin left and Spin right |
| Pause | Menu | P or Esc | II |

Bursts are in games 7 and 8. Shoves are in the races of games 6, 7 and 8. Every move, including each character's own signature moves, is in the move list on the title, main and pause menus. Buttons can be changed in Options.

## Credits

Produced by Jack Orville Rose Jr. The riders, places, music and sounds are original. It includes three.js (MIT) and the Bagel Fat One and Hanken Grotesk typefaces (SIL Open Font License 1.1). See [CREDITS.md](CREDITS.md).
