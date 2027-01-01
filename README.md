# HLS-To-Twitch

## Features

- Reads an HLS stream and publishes it to Twitch over RTMP
- Re-encodes video with H.264 and audio with AAC
- Sends a silent audio track by default, or keeps the source audio when `USE_SILENT_AUDIO=false`
- Optional scaling and padding to a target size set by `WIDTH` and `HEIGHT`
- Restarts FFmpeg automatically if it stops

## Quick start

```bash
pip install -r requirements.txt
cp .env.example .env   # set the HLS URL and your Twitch stream key
python main.py
```

Needs Python 3.10 or newer and FFmpeg on the PATH. Stop with Ctrl+C.

## Stack

Python, FFmpeg, python-dotenv

## License

[PolyForm Noncommercial 1.0.0](LICENSE), © zeroXmrcl
