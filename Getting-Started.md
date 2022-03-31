**<center>Note: We are planning to add Raudio to PyPI. Until then, the method found below can be followed to utilize this program.</center>**
***

## Dependencies
* `flask`
* `ffmpeg-python`
* `gstreamer`
* `gst-plugins-base`
* `gst-plugins-good`
### Basic Discord Bot-Exclusive
* `pycord`
* `youtube_dl`
* `dotenv`

## Demo with Discord bot
1. Follow the setup steps listed in the [README](https://github.com/raudio-project/raudio-bot/blob/main/README.md) of the bot repository.
2. After following the setup steps, the bot should start running once you run `python3 raudio`.
3. Set up your development environment for the server using steps listed in the [README](https://github.com/raudio-project/raudio-server/blob/main/README.md) of the server repository.
4. Run `./src/hls.py [PATH TO SONG.mp3]` in the root of the server repository.
5. Run `./server.py`.
6. In Discord server, type: `!join [NAME OF VOICE CHANNEL]`
7. Commands: `!listen`, `!stop`, `!skip`






## Video Demo
[![Demo video](https://yld.moe/raw/r5O.png)](https://drive.google.com/file/d/1BElcWOi4bPMGhvmtrWqdAZ5P-9I80xB4/view?usp=sharing)

## Architecture
<h1 align="center"><img src="https://yld.moe/raw/d7h.png" alt="Architecture diagram" width="80%"></h1>