git clone https://github.com/OpenMind/OM1.git
cd OM1
git submodule update --init
uv venv

sudo apt-get update
sudo apt-get install portaudio19-dev python3-dev ffmpeg

uv run src/run.py spot
