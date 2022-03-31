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

## Demo
1. Run `hls.py [AUDIO FILE]`
2. Run the server `server.py [OPUS FILE] [IP] [PORT]`
3. Server capability currently loops one OPUS file.
4. Connect to the stream with a client

## Video
[![IMAGE ALT TEXT](https://yld.moe/raw/CrU.png)](https://drive.google.com/file/d/1BElcWOi4bPMGhvmtrWqdAZ5P-9I80xB4/view?usp=sharing)

## Architecture
<h1 align="center"><img src="https://yld.moe/raw/d7h.png" alt="Architecture diagram" width="80%"></h1>