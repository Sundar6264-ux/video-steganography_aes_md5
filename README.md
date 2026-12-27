<picture><source media="(max-width: 767px)" srcset="assets/banner-mobile.svg"><img src="assets/banner.svg" alt="Video steganography: encrypted messages hidden inside video frames" width="100%"></picture>

Encrypts a message with **AES-256-GCM**, hides it across about 100 frames of a video and rebuilds a playable file with its original audio. The decoder finds the pieces, decrypts them and checks that nothing changed.

[Read the paper](https://drive.google.com/file/d/1PMvY5raevR0bQhm9SWLN9nNHKOVoDWsT/view?usp=share_link) | [Sample media and results](https://drive.google.com/drive/folders/14fXWpIY3sSY_ugPZB3izdRYuehcSRkWs?usp=share_link)

<picture><source media="(max-width: 767px)" srcset="assets/flow-mobile.svg"><img src="assets/flow.svg" alt="A message gets an MD5 checksum and AES-256-GCM encryption, is hidden in chosen video frames, rebuilt with the original audio, then extracted, decrypted and verified" width="100%"></picture>

- **Looks unchanged:** in five test videos of about 400 to 1,100 frames, PSNR ran from about 60 to 120 dB. PSNR measures how close a copy is to the original, and higher is closer. The [paper](https://drive.google.com/file/d/1PMvY5raevR0bQhm9SWLN9nNHKOVoDWsT/view?usp=share_link) lists each test.
- **Hidden index:** the list of frames that carry data can itself be hidden in a still image.
- **Two checks:** GCM detects tampering, and the checksum confirms the recovered text.

## Requirements

- **Python** 3.8+
- **FFmpeg** available on your system `PATH`
- Python packages (install via `requirements.txt`):
  - `opencv-python`
  - `stegano`
  - `pycryptodome`
  - `pillow`
  - `termcolor`
  - `pyfiglet`

Create and activate a virtual environment (recommended), then install deps:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

A sample `requirements.txt` (if you need one):

```
opencv-python
stegano
pycryptodome
pillow
termcolor
pyfiglet
```

---

## Usage

### 1. Encode a message
Run the encoder and follow prompts:

```bash
python src/encode.py
```
- Enter the text you want to hide.
- Provide frame indices when asked (e.g. `2 3 4 ... 89`).
- Choose whether to store frame numbers in a still image.
- On success:
  - A new `video.mov` is created with the hidden message.
  - If chosen, frame numbers are saved in `image-enc.png`.

### 2. Decode a message
Run the decoder and follow prompts:

```bash
python src/decode.py
```
- Provide the path to the stego video (e.g. `video.mov`).
- Choose how to supply frame indices:
  - manually,
  - from the still image (e.g. `image-enc.png`),
  - or scan all frames.
- The hidden message is revealed after integrity verification.

---

## Example (Interactive)

**Encoding**
```
Enter text to hide inside video.
Enter Text : Hello World
```

**Decoding (sample output)**
```
[MD5 verified ]
Decoded Message: Hello World
```

---

## How It Works (High Level)

1. **Plaintext → Ciphertext**: `aes_utils.py` encrypts input using AES-256-GCM (random nonce per run).  
2. **Integrity Snapshot**: `md5_utils.py` computes MD5 over the plaintext for a lightweight check.  
3. **Embedding**: `encode.py` splits ciphertext and embeds bits into specified video frames via LSB.  
4. **Muxing**: frames are reassembled into `video.mov` while preserving original audio (via FFmpeg).  
5. **Extraction**: `decode.py` reads frames, collects embedded bits, and reconstructs ciphertext.  
6. **Decryption + Verify**: decrypt via AES-GCM, compare plaintext MD5 with stored MD5, print message.

---

## Security Notes (Read Before Use)

- **GCM already provides integrity/authenticity.** MD5 here is an *additional* lightweight check and **not** a substitute for cryptographic authenticity.  
- **MD5 is not collision-resistant.** Do **not** use MD5 for security decisions in adversarial settings; rely on AES-GCM’s auth tag.  
- **Operational security matters.** Steganography can be detected with advanced analysis. Treat this as an educational/demo tool.

---

## Troubleshooting

- **FFmpeg not found**: Ensure `ffmpeg` is installed and on your `PATH` (e.g., `ffmpeg -version` prints a version).  
- **Codec/format errors**: Convert your carrier video to a standard codec (e.g., H.264 MP4) before encoding.  
- **Out-of-range indices**: Make sure frame indices exist in the chosen video.  
- **Decode fails / MD5 mismatch**: Wrong frame indices, damaged video, or wrong key/nonce can cause failures.

---

## Acknowledgments

- OpenCV for video handling
- Stegano for steganographic primitives
- PyCryptodome for AES-GCM
- FFmpeg for muxing

---

## Disclaimer

This repository is for **educational and research** purposes. Ensure you have legal rights to any media you process and comply with local laws and institutional policies.


---

Built by [Soma Sundar Mamilla](https://somasundar.dev) | [LinkedIn](https://www.linkedin.com/in/soma-mamilla) | [More projects](https://github.com/Sundar6264-ux)
