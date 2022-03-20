[[Help, I kept the same container for avi]]

Open up the docker cli and type bash
Paste the below commands.

echo "for f in *.avi; do
        ffmpeg  -c:v hevc -i "$f" -map 0 -c copy  -y "${f%.*}.mp4"
done" >/usr/local/bin/remux.sh

chmod 755 /usr/local/bin/remux.sh

Use the cd command to change directories from your root directory into the directories with the afflicted .avi files.
Once you cd into the directory, use the remux.sh command to fix the .avi file that were affected.
