Welcome to the Fly_game wiki!

This is a game about flying duck (or horse). 
Rules:
- use arrow keys for moving 
- avoid walls and bombs 
- collect stars 

Both bombs and stars have 2 types of effects:
1) change character size (last for 10 seconds)
2) change amount of lives (+1 or -2)

There are 2 game modes:
1) Endless: survive as long as you can, your result is recorded in high scores.
2) Reach finish: survive 45 seconds and collect up to 3 stars.

You can choose character, game mode and also interface language in settings.

Detailed documentation on classes can be found in build\html after running >doit html.

For downloading package with game you can:
- run command doit wheel, you will receive .whl file in distress folder
- create python environment using: \
python -m venv game_env \
cd game_env \
. bin/activate 
- then install .whl file using command: \
 pip install <path_to_whl_file>
- finally run installed package with:\
 python -m app