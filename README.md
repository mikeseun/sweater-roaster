# Ugly Sweater README Roaster

A tacky Christmas agent that reads a public GitHub repo, roasts its README and suggests three fixes.
Built for Fly.io Hack-mas 2026.

- Runs on a Fly.io Sprite
- Uses the GitHub and Google Gemini Sprites connectors, so no keys are stored on the Sprite
- Refuses private repos

## Run it (inside a Sprite with both connectors)

Replace the two connector IDs at the top of `roaster.py` with your own.

    python3 roaster.py owner/repo     # one roast in the terminal
    python3 roaster.py --serve        # web page on port 8080
