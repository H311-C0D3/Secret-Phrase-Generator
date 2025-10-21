# 🔐 BIP-39 Mnemonic Generator

**Live Demo:** https://H311-C0D3.github.io/Secret-Phrase-Generator

A secure, offline BIP-39 mnemonic phrase generator with advanced obfuscation and modern iOS/macOS-style UI.

![BIP-39 Generator](https://img.shields.io/badge/BIP--39-Compliant-green)
![Security](https://img.shields.io/badge/Security-Advanced%20Obfuscation-red)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## ✨ Features

- ✅ **Generate 12 or 24-word BIP-39 phrases** - Compatible with all major crypto wallets
- ✅ **Offline Operation** - No network requests, all crypto operations client-side
- ✅ **Checksum Validation** - Verify phrase integrity with BIP-39 spec compliance
- ✅ **Modern Apple-Style UI** - Clean, responsive design with dark mode support
- ✅ **Advanced Obfuscation** - Code protection with multiple tamper-detection layers
- ✅ **Copy to Clipboard** - One-click phrase copying
- ✅ **Hide/Show Toggle** - Privacy-focused display option

## 🛡️ Security

- All cryptographic operations happen **client-side** using WebCrypto API
- No data transmitted over the network
- Advanced JavaScript obfuscation with 174+ unique variables
- Tamper protection with integrity checks every 5 seconds
- Official BIP-39 wordlist (2048 words) verified against bitcoin/bips repo

## 🎨 Tech Stack

- **HTML5/CSS3** - Modern, responsive design
- **JavaScript** - Obfuscated with [obfuscator.io](https://obfuscator.io)
- **WebCrypto API** - Cryptographically secure random number generation
- **BIP-39 Standard** - Compliant with Bitcoin Improvement Proposal 39

## 🚀 How It Works

1. **Entropy Generation** - Uses `crypto.getRandomValues()` for cryptographically secure randomness
2. **Checksum Calculation** - Computes SHA-256 hash and appends checksum bits
3. **Word Mapping** - Converts 11-bit indices to BIP-39 wordlist entries
4. **Validation** - Verifies phrases with spec-compliant checksum verification

## 📖 Usage

1. Visit the [live demo](https://H311-C0D3.github.io/Secret-Phrase-Generator)
2. Choose 12 or 24 words
3. Click **Generate** to create a new phrase
4. Click **Validate** to verify checksum integrity
5. Click **Copy** to copy to clipboard
6. Import into any BIP-39 compatible wallet (MetaMask, TrustWallet, etc.)

## ⚠️ Important Notes

- **Educational Project** - Built for a school presentation on cryptographic web applications
- **Security Warning** - Never share your mnemonic phrases with anyone
- **Backup** - Always store recovery phrases securely offline
- **Test First** - Test with small amounts before using for real funds

## 👨‍💻 Developer

Created by **H311-C0D3** © 2025

## 📄 License

MIT License - See LICENSE file for details

## 🔗 References

- [BIP-39 Specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
- [Official BIP-39 Wordlist](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt)
- [WebCrypto API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)

---

*Built with ❤️ for educational purposes | School Project 2025*
