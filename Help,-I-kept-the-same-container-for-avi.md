Help, I kept the same container for .avi!

So, we kept the same container for .avi and tried to use x265. The .avi files are no longer playable.
AVI format does not support x265, but can be salvaged with a little manual work.

Open your docker CLI and type bash

Next, type:

echo "for f in *.avi; do
        ffmpeg  -c:v hevc -i "$f" -map 0 -c copy  -y "${f%.*}.mp4"
done" >/usr/local/bin/remux.sh

chmod 755 /usr/local/bin/remux.sh

Now, we have a command called remux.sh that will do a remux and copy the contents of the .avi file into a .mp4 file that will now be playable from your frontends.




