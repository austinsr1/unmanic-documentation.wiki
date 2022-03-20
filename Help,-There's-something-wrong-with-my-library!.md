[[Help, I kept the same container for avi]]


echo "for f in *.avi; do
        ffmpeg  -c:v hevc -i "$f" -map 0 -c copy  -y "${f%.*}.mp4"
done" >/usr/local/bin/remux.sh

chmod 755 /usr/local/bin/remux.sh
