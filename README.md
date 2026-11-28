# First Contact

**WHACK 26 winner (Marshall Wace).** By whack_a_snake.

The theme was New Worlds. First Contact is a game about meeting one. An alien
ambassador describes its home planet in 12×12 pixel drawings, and a listener on
a second computer watches through a webcam and builds the world it thinks it is
being shown.

<p align="center">
  <img src="screenshots/menu.jpg" width="520" alt="The First Contact menu on a Mac desktop">
</p>

## Be the alien

| ![The ambassador announces its next drawing](screenshots/alien-speaks.jpg) | ![The ambassador holds up a drawing of an octopus](screenshots/alien-draws.jpg) |
|:--:|:--:|
| It says what it is about to draw | Then it holds the drawing up |

The ambassador stands on a planet generated at random, with its own suns, wind,
animals, food, terrain and weather. It takes those facts one at a time, says
what is coming, then raises a whiteboard and draws. Claude plays the ambassador
and makes every drawing. The magenta frame is how the listener's webcam finds
the board.

## Be the listener

![The listener reads a drawing and imagines the alien's world](screenshots/listener.jpg)

Point the second computer's webcam at the alien's screen. The listener spots
the board, reads its pixels (bottom left) and guesses what they mean. Its own
ambassador thinks aloud on the left, and the world it imagines takes shape on
the right. The guesses are often sweetly wrong. Here it has pictured rain and a
gale on a planet with snow and a light breeze, and it never worked out the
octopuses.

## Be Earth

![Drawing a house on the board, with Earth behind it](screenshots/earth.jpg)

Draw on the board yourself, with Earth behind it, and see what a listener makes
of your planet. `npm run phone` serves this mode to a phone on the same network.
