# KRYPTOS website package

## Folder structure
- `index.html` — KRYPTOS home page
- `rsa/index.html` — RSA Laboratory (existing RSA tool + KRYPTOS navigation)
- `hash/index.html` — HASH Laboratory (SHA-256 / SHA-384 / SHA-512 / SHA-1 learning tool)

## Deploy to the existing GitHub Pages repository
1. Download and extract this ZIP.
2. Open the repository `rsa-laboratory` on GitHub.
3. Upload the contents of the extracted `kryptos_site` folder to the repository root.
   - Replace the old root `index.html` with the new KRYPTOS home page.
   - Add the `rsa` folder and its `index.html`.
   - Add the `hash` folder and its `index.html`.
4. Commit the changes to the `main` branch.
5. Wait for GitHub Pages to publish, then open the repository's Pages URL.

The RSA page is preserved from the latest RSA Laboratory HTML, with only its page title, accent color, footer, and top navigation adapted to KRYPTOS. The HASH page uses the browser Web Crypto API. Use HTTPS (GitHub Pages provides HTTPS).

## Safety notes
This project is for learning and experimentation. Do not use it to protect real sensitive information. SHA-1 is included only for educational comparison and should not be used for security. A plain cryptographic hash is not a password-storage scheme.
