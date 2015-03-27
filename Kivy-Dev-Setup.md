## Set up Kivy dev in Ubuntu 14.04.2

Open a terminal, and enter the following commands
```bash
sudo add-apt-repository -y ppa:thopiekar/pygame
sudo add-apt-repository -y ppa:kivy-team/kivy-daily
sudo apt-get update
sudo apt-get install -y pkg-config python-setuptools python-pygame python-opengl \
  python-gst0.10 python-enchant gstreamer0.10-plugins-good python-dev \
  build-essential libgl1-mesa-dev libgles2-mesa-dev python-kivy kivy-examples

sudo pip install cython
```

## Build and push to android device

Connect device via usb, and enter following
```bash
buildozer android debug deploy run
```