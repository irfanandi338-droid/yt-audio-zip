# yt-audio-zip

Downloader audio YouTube (mode banyak link satuan atau 1 playlist/Mix) dengan progress bar, hitungan `1/total`, estimasi `ETA`, dan otomatis dikemas ke `YouTubeAudio.zip`.

## Menjalankan
```bash
python src/yt_zip.py
cat << 'EOF' > src/yt_zip.py
import os
import threading
import zipfile
from concurrent.futures import ThreadPoolExecutor, as_completed
import yt_dlp
from tqdm import tqdm

folder = "MusikYouTube"
zip_filename = "YouTubeAudio.zip"
os.makedirs(folder, exist_ok=True)

lock = threading.Lock()

BAR_FORMAT = (
    "{desc} |{bar}| {n_fmt}/{total_fmt} unduhan "
    "[{percentage:3.0f}%] | Elapsed: {elapsed} | ETA: {remaining}"
)


def make_pbar(total, desc):
    return tqdm(
        total=total,
        desc=desc,
        unit="file",
        dynamic_ncols=True,
        bar_format=BAR_FORMAT,
    )


def get_playlist_entries(url, max_items):
    opts = {
        "quiet": True,
        "no_warnings": True,
        "extract_flat": "in_playlist",
        "playlist_items": f"1-{max_items}",
        "ignoreerrors": True,
    }
    entries = []
    with yt_dlp.YoutubeDL(opts) as ydl:
        info = ydl.extract_info(url, download=False)
        if not info:
            return []
        if "entries" in info:
            for e in info["entries"]:
                if e and e.get("url"):
                    entry_url = e["url"]
                    if not entry_url.startswith("http"):
                        entry_url = f"https://www.youtube.com/watch?v={entry_url}"
                    entries.append(entry_url)
                elif e and e.get("id"):
                    entries.append(f"https://www.youtube.com/watch?v={e['id']}")
        else:
            entries.append(info.get("webpage_url") or url)
    return entries


def download_audio(url, outtmpl, pbar):
    ydl_opts = {
        "format": "bestaudio/best",
        "outtmpl": outtmpl,
        "noplaylist": True,
        "ignoreerrors": True,
        "quiet": True,
        "no_warnings": True,
        "postprocessors": [
            {
                "key": "FFmpegExtractAudio",
                "preferredcodec": "mp3",
                "preferredquality": "192",
            }
        ],
    }
    try:
        with yt_dlp.YoutubeDL(ydl_opts) as ydl:
            ydl.download([url])
    except Exception as e:
        with lock:
            tqdm.write(f"Gagal download {url}: {e}")
    finally:
        with lock:
            pbar.update(1)


def main():
    print("=== DOWNLOADER AUDIO YOUTUBE TO ZIP ===")
    print("1. Banyak link satuan (tempel langsung di Termux)")
    print("2. 1 Playlist YouTube / Mix")
    pilihan = input("\nPilih mode (1 atau 2): ").strip()

    if pilihan == "1":
        print("\nTempel semua link YouTube Anda (pisahkan baris/spasi/koma).")
        print("Tekan ENTER pada baris kosong atau ketik 'selesai' untuk mulai:")
        links = []
        while True:
            baris = input().strip()
            if not baris or baris.lower() == "selesai":
                break
            for bagian in baris.replace(",", " ").split():
                if bagian.startswith("http"):
                    links.append(bagian)

        links = list(dict.fromkeys(links))
        if not links:
            print("Tidak ada link valid yang dimasukkan!")
            return

        outtmpl = os.path.join(folder, "%(title)s.%(ext)s")
        with make_pbar(len(links), "🎵 Satuan") as pbar:
            with ThreadPoolExecutor(max_workers=5) as executor:
                futures = [
                    executor.submit(download_audio, url, outtmpl, pbar)
                    for url in links
                ]
                for f in as_completed(futures):
                    f.result()

    elif pilihan == "2":
        playlist_url = input("\nTempel link playlist YouTube: ").strip()
        if not playlist_url:
            print("URL tidak boleh kosong!")
            return

        batas_input = input("Maksimal jumlah lagu (default 20): ").strip()
        max_items = int(batas_input) if batas_input.isdigit() and int(batas_input) > 0 else 20

        print("\nMembaca daftar video di playlist...")
        entries = get_playlist_entries(playlist_url, max_items)
        if not entries:
            print("Gagal membaca isi playlist atau playlist kosong!")
            return

        outtmpl = os.path.join(folder, "%(playlist_index)02d - %(title)s.%(ext)s")
        with make_pbar(len(entries), "🎵 Playlist") as pbar:
            with ThreadPoolExecutor(max_workers=3) as executor:
                futures = [
                    executor.submit(download_audio, url, outtmpl, pbar)
                    for url in entries
                ]
                for f in as_completed(futures):
                    f.result()
    else:
        print("Pilihan tidak valid!")
        return

    file_count = 0
    with zipfile.ZipFile(zip_filename, "w", zipfile.ZIP_DEFLATED) as zipf:
        for root, _, files in os.walk(folder):
            for file in sorted(files):
                if file.endswith(".mp3"):
                    zipf.write(os.path.join(root, file), arcname=file)
                    file_count += 1

    print(f"\n✅ Selesai! {file_count} file MP3 dikemas ke '{zip_filename}'.")


if __name__ == "__main__":
    main()
