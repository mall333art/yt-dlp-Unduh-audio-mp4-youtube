# Unduh Audio & MP4 playlist Youtube

## Perintah dasar

```
# Buka folder
cd ~/YoutubeKu

# Jika belum ada folder nya
mkdir -p ~/YoutubeKu
cd ~/YoutubeKu

# Masukkan link youtube mp3
yt-dlp -x --audio-format mp3 --yes-playlist \
-o "%(playlist)s/%(playlist_index)s - %(title)s.%(ext)s" \
"LINK NYA"

# Masukkan link youtube mp4
yt-dlp -f "mp4" --yes-playlist \
-o "%(playlist)s/%(playlist_index)s - %(title)s.%(ext)s" \
"LINK NYA"
```
