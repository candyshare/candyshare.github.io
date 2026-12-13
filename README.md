# CandyShare

Direct browser-to-browser file sharing with no cloud storage server.

**Live:** [candyshare.github.io](https://candyshare.github.io)

## Features
- **Direct P2P Transfer:** Files stream directly between devices over WebRTC DataChannels without being uploaded to any server.
- **No Server File Size Limit:** Transfer large files directly from sender to receiver (limited only by browser memory and connection stability).
- **Hybrid Post-Quantum E2EE:** Secured with ML-KEM-768 + ECDH P-256 key exchange and AES-256-GCM per-chunk encryption, with a 6-hex Safety Code for peer verification.
- **Zero Setup:** Share a 6-character code or direct link to connect instantly—no sign-up or installation required.
- **Minimal & Fast:** Clean single-file architecture with Paper White and Pure AMOLED Dark themes.

## How It Works
1. **Send:** Drop files to generate a 6-character share code or link.
2. **Connect:** The receiver enters the code or opens the link.
3. **Transfer:** Both browsers establish an encrypted WebRTC tunnel and transfer chunks directly.
