# KRYPTOS website package

## Folder structure
- `index.html` — KRYPTOS home page
- `rsa/index.html` — RSA Laboratory (RSA encryption/decryption and key management)
- `hash/index.html` — HASH Laboratory (SHA-256 / SHA-384 / SHA-512 / SHA-1 learning tool)
- `signature/index.html` — SIGNATURE Laboratory (RSA-PSS / SHA-256 signing and verification)

## Deploy to the existing GitHub Pages repository
1. Download and extract this ZIP.
2. Open the repository `rsa-laboratory` on GitHub.
3. Upload the contents of the extracted folder to the repository root, keeping the folder structure.
   - Replace the old root `index.html` with the new KRYPTOS home page.
   - Replace the existing `rsa/index.html` and `hash/index.html` with the included versions.
   - Add `signature/index.html` in a new `signature` folder.
   - Replace `README.txt` if desired.
4. Commit the changes to the `main` branch.
5. Wait for GitHub Pages to publish, then open the repository's Pages URL.

The signature lab uses the browser Web Crypto API with RSA-PSS and SHA-256. Key generation, signing, and verification happen in the browser. Private-key export is available for learning; protect any exported private key carefully. Use HTTPS (GitHub Pages provides HTTPS).

## Safety notes
This project is for learning and experimentation, not for protecting real sensitive information. SHA-1 in the HASH lab is included only for educational comparison and should not be used for security. A plain cryptographic hash is not a password-storage scheme. A successful signature check verifies the signature/message relationship with the supplied public key; it does not by itself prove who owns that key.


追加研究部門：
04 AES Laboratory - AES-GCM暗号化・復号
05 HMAC Laboratory - HMAC-SHA-256生成・検証
06 KEY EXCHANGE Laboratory - ECDH P-256共有秘密導出
07 ENCODING Laboratory - Base64・16進数変換
08 CERTIFICATE Laboratory - X.509 PEM fingerprint
