Pimoroni creates a Python library for each pHAT. Walkthrough the [Getting Started with Touch pHAT](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-touch-phat) tutorial to learn more about it.

## Pearl Presses

Pearl Presses is a Simon Says based game written in Python using the Touch pHAT library. You can find the Python script in the code section of this repo. 

Run the game using the command:

```shell
python PearlHacks/pearl_presses.py
```

You will be asked to press **Enter** (⏎) on the Touch pHAT. From there try your best to repeat an ever-growing sequence of LED lights the pHAT flashes for you.

### Hack the game

Try enhancing the Python game to:
* Print the game's sequence and the sequence the player entered to show where the player messed up.
* Display an animation sequence when the game starts so that the player has more time to get ready.
* Keep track of the high score so the player can try to beat it.
* Add a timer to limit how much time a player has to try to repeat the sequence.
* Let the player choose different difficulty levels (less LEDs in play, less time to respond, faster LED displays, etc.) to vary the game play.

## Additional Reading
* [Physical Computing with Python](https://projects.raspberrypi.org/en/projects/physical-computing)