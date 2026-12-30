# Ugly Sweater README Roaster

A gloriously tacky Christmas elf that reads a public GitHub repo, roasts its README, suggests three fixes and rates it out of 10. Built for Fly.io Hack-mas 2026.

**Turn your sound on.**

## What you get

- A festive roast and three fixes based on the README and file list
- A swinging knitted sweater with your score on it
- A squeaky elf that reads the roast aloud, plus Jingle Bells
- Blinking lights, falling snow, a sleigh, raining presents and a sparkly mouse trail

## How it works

- Runs on a Fly.io Sprite
- Reads the repo through the GitHub Sprites connector
- Writes the roast through the Google Gemini Sprites connector
- No API keys are stored on the Sprite
- Refuses private repos

## Run it (inside a Sprite with both connectors)

Replace the two connector IDs at the top of `roaster.py` with your own.

    python3 roaster.py owner/repo     # one roast in the terminal
    python3 roaster.py --serve        # web page on port 8080
