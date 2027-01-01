# SmoothPlay

24fps movie ko **live 60fps smooth** chalane wala iPhone player — VLC wale interface aur options ke saath, premium dark-glass UI mein. Projector ke liye bana hai: USB-C to HDMI cable se jodo, video badi screen par full-screen, controls phone par.

Bundle ID: `com.personal.smoothplay` · iOS 26 · SwiftUI · koi third-party dependency nahi

## Smooth modes (live switch hote hain)

| Mode | Kaise kaam karta hai | Kab use karein |
|---|---|---|
| **AI Quality** | Apple ki low-latency AI motion interpolation (`VTLowLatencyFrameInterpolation`, SmoothClip wala engine) beech ke asli frames banati hai + chhoti video ko Lanczos upscale karke 1080p tak saaf karti hai | Best smoothness/quality. Phone garam hoga, charger lagakar dekhein |
| **Fast 2x** | Pichle aur naye frame ka 50% blended frame beech mein — 24→48, 30→60 | Halka mode, kam garam, kam battery. Bhaari 4K/1080p file ke liye |
| **Off** | Asli frames, koi processing nahi | Battery bachani ho |

App source resolution/fps dekh kar mode suggest bhi karta hai. Phone zyada garam ho to AI mode apne aap Fast 2x par switch ho jata hai. Screen par source → output fps badge aur asli on-screen fps dikhta hai.

## VLC wale options

- **Library** — Files/Photos se import, folders mein grouping, search, grid/list view, thumbnails, rename/delete
- **Continue Watching** — resume position har 5 second save, jahan chhoda wahi se shuru
- **Formats** — MP4, MOV, M4V (AVFoundation jo chala sake). MKV import hota hai lekin iPhone codec support na ho to friendly message aata hai — SmoothClip se MP4 convert karke chalao
- **Subtitles** — embedded tracks + external `.srt` import, size aur delay (±5s) adjust
- **Audio tracks** — Hindi/English track chunna, audio delay adjustment
- **Equalizer** — 5-band biquad EQ (MTAudioProcessingTap se asli processing): Flat, Bass Boost, Treble Boost, Voice, Movie, Music, Night
- **Speed** — 0.5x se 2x
- **Gestures** — left swipe brightness, right swipe volume, horizontal swipe seek, double-tap ±10s
- **Picture** — aspect Fit / Fill-Crop / 16:9 / 4:3 / 1:1, rotate 90°
- **Sleep timer**, **background audio play** (lock screen controls ke saath), **PiP**
- **Network stream** — MP4 / HLS (.m3u8) link seedha chalao
- **Playlist** — next/previous, movie khatam hone par agli apne aap

## Projector mode

USB-C to HDMI cable se projector/TV jodte hi video external display par full-screen (1080p mode prefer hota hai) aur phone par sirf controls rehte hain. Subtitles badi screen par bhi dikhte hain.

## Sachi limitations

- **Netflix/Prime/Hotstar jaise protected apps ki movie nahi chalegi** — sirf apni files aur seedhe video links. Ye har aise player ki limit hai, SVPlayer ki bhi.
- **MKV** iPhone par tabhi chalega jab andar ke codec AVFoundation support kare (aksar nahi karta). Convert karna padega.
- **AI Quality mode garam karta hai** aur battery tez khaata hai — real-time interpolation bhaari kaam hai. 1080p source par processing 1080p par capped hai taaki live handle ho sake; 4K file Fast 2x mein behtar chalegi.
- Smoothness source par nirbhar hai: 24fps → 48fps asli doubling hai, 60fps badge target hai — display cadence ke hisaab se frames dikhte hain.
- PiP mein video asli frames par chalta hai (smoothing phone screen/projector ke liye hai), audio background mein chalta rehta hai.

## Build

Codemagic workflow `Build IPA`: `SmoothPlay.zip` unzip → `xcodegen` → `xcodebuild` (unsigned) → `SmoothPlay.ipa` artifact. Push to `main` par auto-trigger.
