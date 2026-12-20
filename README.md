# STT using TinyASR

O'zbek tilidagi nutqni matnga aylantiruvchi **lokal veb-sayt**. Mikrofondan yozing yoki audio fayl yuklang, natija bir necha soniyada tayyor. Hammasi sizning kompyuteringizda ishlaydi: audio internetga chiqmaydi, GPU ham kerak emas.

Aniqlash [tinyasr](https://github.com/dkaraush/tinyasr) kutubxonasi va uning o'zbek modeli (~33 MiB, INT4) orqali bajariladi. Bu loyiha esa unga qulay veb-interfeys beradi.

## Imkoniyatlar

- Mikrofondan yozish (jonli ovoz darajasi ko'rsatkichi bilan)
- Audio fayl yuklash yoki sudrab tashlash: mp3, wav, m4a, ogg, webm
- Tilni tanlash: `uz-Latn` (lotin), `uz-Cyrl` (kirill), `uz-Latin-Russian`, `en`
- **Tezkor** va **Aniqroq** rejimlar
- Natijani nusxalash yoki `.txt` qilib saqlash
- Har bir so'z uchun vaqt belgilari
- Offlayn va xususiy: hech narsa tashqi serverga yuborilmaydi
- `ffmpeg` kerak emas: audioni brauzerning o'zi 16 kHz mono formatiga o'tkazadi

## Qanday ishlaydi

```
Brauzer                                   Python (Flask)              tinyasr
┌──────────────────────────┐   float32    ┌─────────────────┐  ctypes  ┌──────────────┐
│ mikrofon / fayl          │ ───────────▶ │ app.py          │ ───────▶ │ tinyasr.dll  │
│ 16 kHz mono ga o'tkazish │   PCM        │ /api/transcribe │ ◀─────── │ uz.tzf model │
└──────────────────────────┘ ◀─────────── └─────────────────┘   JSON   └──────────────┘
                              matn + vaqt
```

## O'rnatish va ishga tushirish (Windows)

Talab: **Python 3.9+ (64-bit)** va Git. Rust yoki C++ kompilyator kerak emas.

```bash
git clone https://github.com/rahmonovshaxzod11/STTtinyasr.git
cd STTtinyasr
pip install -r requirements.txt
python app.py
```

Brauzerda oching: **http://localhost:5000**

**Birinchi ishga tushishda** o'zbek modeli (~34 MB) va nutq detektori (~2 MB) [tinyasr repozitoriyasidan](https://github.com/dkaraush/tinyasr/tree/main/models) avtomatik yuklab olinadi va `models\` papkasiga saqlanadi. Keyingi safar internet kerak emas.

Mikrofon faqat `localhost` yoki HTTPS orqali ishlaydi. Brauzer ruxsat so'raganda "Allow" ni bosing.

> `bin\tinyasr.dll` tayyor (Windows x64) kutubxona. Agar DLL ishga tushmasa, [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) ni o'rnating.

## Kutubxonani o'zingiz qurish

Linux, macOS yoki ARM kompyuterda (yoki tayyor DLL ga ishonmasangiz) tinyasr ni o'zingiz quring.

1. [Rust](https://rustup.rs) o'rnating (`rustup default stable`). Windows'da qo'shimcha: Visual Studio Build Tools, **"Desktop development with C++"** komponenti bilan.
2. tinyasr ni quring:
   ```bash
   git clone https://github.com/dkaraush/tinyasr
   cd tinyasr
   cargo rustc --lib --release --features c-api --crate-type cdylib
   ```
3. Chiqqan faylni (`target/release/tinyasr.dll`, Linux'da `libtinyasr.so`, macOS'da `libtinyasr.dylib`) shu loyihadagi `bin/` papkasiga nusxalang.

Ixtiyoriy: tinyasr papkasini boshqa joyda saqlasangiz, `TINYASR_DIR` orqali ko'rsating:

```bash
set TINYASR_DIR=C:\yo'l\tinyasr
```

`app.py` kutubxonani shu tartibda izlaydi: `bin/`, `target/release/`, so'ng papkaning o'zi.

## Tezlikni oshirish

tinyasr protsessorda ishlaydi, GPU ishlatilmaydi. Tezlashtirish uchun:

| Nima qilish kerak | Ta'siri |
| --- | --- |
| **Tezkor** rejimni tanlash (standart) | Beam search o'rniga greedy: eng tez |
| Tilni aniq tanlash (`uz-Latn`), "Avtomatik" emas | Avtomatik rejim hamma tillarda ishlaydi, ~4x sekinroq |
| `set TINYASR_THREADS=6` | Threadlar soni (standart: mantiqiy yadrolarning yarmi, 8 gacha) |
| Noutbukni zaryadga ulash, "Best performance" rejimi | Protsessor chastotasi tushmaydi |
| `set RUSTFLAGS=-C target-cpu=native` bilan qayta qurish | Sinab ko'rish mumkin, farq bermasligi ham mumkin |

Natija ostida har safar "necha marta real vaqtdan tez" ishlagani ko'rsatiladi.

## Muammolarni hal qilish

| Xato | Yechim |
| --- | --- |
| `linker 'link.exe' not found` | Visual Studio Installer orqali "Desktop development with C++" ni o'rnating |
| Model yuklanmadi / yuklab bo'lmadi | Internetni tekshiring yoki `.gz` fayllarni qo'lda yuklab, `models` papkasiga qo'ying (havola xabarda chiqadi) |
| `OSError ... tinyasr.dll` | Python 32-bit bo'lishi mumkin (64-bit kerak) yoki Visual C++ Redistributable o'rnatilmagan |
| Mikrofon ishlamayapti | `localhost` orqali oching, brauzerda mikrofon ruxsatini yoqing |
| Audio o'qilmadi | Boshqa format sinab ko'ring (wav, mp3) |

## Aniqlik haqida

tinyasr muallifining ma'lumotlariga ko'ra, o'zbek (lotin) uchun FLEURS testida WER ~10.1%, Common Voice 17 da ~6.6%. Ya'ni ko'p gaplar to'g'ri chiqadi, lekin xatolar bo'ladi, ayniqsa shovqinli yozuvlarda, ismlarda va lahjalarda. Muhim matnlarni qo'lda tekshiring.

## Loyiha tuzilishi

```
STTtinyasr/
├── app.py            # Flask server + veb-interfeys (bitta fayl)
├── bin/
│   └── tinyasr.dll   # tayyor kutubxona (Windows x64)
├── requirements.txt
├── .gitignore
└── README.md
```

## Litsenziya va minnatdorchilik

- **[tinyasr](https://github.com/dkaraush/tinyasr)** (Dmytro Karaush va hammualliflar) va uning model fayllari **GPL-3.0 yoki undan keyingi** litsenziya ostida. Ilovangizni tarqatsangiz, uning manba kodini ham ochishingiz kerak. Shu sababli ushbu loyiha ham GPL-3.0 ostida tarqatilishi mo'ljallangan.
- Modellar asosan [YODAS v3](https://huggingface.co/datasets/espnet/yodas) (CC BY 3.0) ustida o'qitilgan. O'zbek modeli [kotib.ai](https://kotib.ai) bilan hamkorlikda yaratilgan.
- Nutqni aniqlash uchun [Silero VAD](https://github.com/snakers4/silero-vad) (MIT) ishlatiladi.
- Bu repozitoriyda tinyasr kutubxonasining tayyor DLL nusxasi (`bin/`) bor; uning manba kodi: https://github.com/dkaraush/tinyasr. Model fayllari repoga kiritilmagan, ular tinyasr repozitoriyasidan avtomatik yuklab olinadi.
