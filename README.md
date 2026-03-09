# test_embedded_ros


2) second task:

sudo apt update
sudo apt install -y \
  gstreamer1.0-tools \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav


запуск
gst-launch-1.0 v4l2src device=/dev/video0   ! image/jpeg,width=640,height=480,framerate=30/1   ! jpegdec   ! videoconvert   ! x264enc tune=zerolatency speed-preset=ultrafast bitrate=2000   ! rtph264pay config-interval=1 pt=96   ! udpsink host=127.0.0.1 port=5000
