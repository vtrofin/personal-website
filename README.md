# Trofin.me

## Project setup

```
npm install
```

### Compiles and hot-reloads for development

- Run with the vercel serverless api

```
npm run serve_api
```

- Run just the vueJS front-end

```
npm run serve
```

### Compiles and minifies for production

```
npm run build
```

### Lints and fixes files

```
npm run lint
```

## Configure the app

### Customize configuration

See the Vuejs CLI [Configuration Reference](https://cli.vuejs.org/config/).

### Debugger config

Just use regular old Launch Chrome configuration

### Prettier setting for vue files.

```
// settings.json
"[vue]": {
  "editor.defaultFormatter": "esbenp.prettier-vscode"
},
```

### Env variables

```
CLIENT_ID=
CLIENT_SECRET=
REFRESH_TOKEN=
SENDER_EMAIL=testmaa33@gmail.com
RECEIVER_EMAIL=
REDIRECT_URL=https://developers.google.com/oauthplayground
VITE_APP_CONTACT_TOKEN=
```

- Set up Vercel production env variables [here](https://vercel.com/victortrofin/personal-website/settings/environment-variables)
- Notes about [VueJS and env variables](https://cli.vuejs.org/guide/mode-and-env.html#example-staging-mode)

## Contact form

- [App page](https://console.developers.google.com/apis/credentials?project=send-email-from-web-form) (testmaa33@gmail.com)
- Get refresh token [here](https://developers.google.com/oauthplayground/) => Settings => Use your own OAuth credentials
- Add refresh token to .env file for dev.
- Add refresh token to [secret](https://vercel.com/docs/cli#commands/secrets). Link secret to [prod env](https://vercel.com/docs/environment-variables#)
- If you ever have an `Error: unauthorized_client` when sending email, make sure that you've added the oauth clientid oauth client secret in the playground's [settings](https://github.com/nodemailer/nodemailer/issues/564#issuecomment-763905865)

### Vercel docs:

- See limits [here](https://vercel.com/docs/platform/limits#serverless-function-size)
- Vercel CLI [reference](https://vercel.com/docs/cli#commands/overview/basic-usage)
- Notes about [Vercel and env variables](https://vercel.com/docs/environment-variables#development-environment-variables)

## Check HTTPS encryption

Vercel handles HTTPS for this site. The app does not. Vercel offers `X25519MLKEM768` on every deployment. That group is X25519 and ML-KEM-768 together. You do not set this in `vercel.json`. Chrome 131 and newer, Firefox 132 and newer, and Safari 26 use it on their own. Vercel documents the group on [Encryption and TLS](https://vercel.com/docs/cdn-security/encryption).

To check the live site from your computer, run this command.

```bash
echo | openssl s_client -connect trofin.me:443 -servername trofin.me -tls1_3 -groups X25519MLKEM768 2>&1 | grep -E "Negotiated TLS|Cipher is|Protocol:|alert|error:"
```

The site is using hybrid post-quantum encryption when the first line is `Negotiated TLS1.3 group: X25519MLKEM768`. A result that is not vulnerable looks like this.

```text
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

The session key comes from X25519 and ML-KEM-768 together. Someone who records the session cannot read it later by breaking only RSA-2048. They also cannot read it later by breaking only X25519. Both parts of the key have to fail. In TLS 1.3 the certificate only signs the handshake. The certificate does not carry the session key.

If you offered `X25519MLKEM768` and the first line names a group with no ML-KEM, the site did not accept the hybrid group. Those groups include `X25519` and `secp256r1`. Someone who records that session can decrypt it later if they break X25519. That result is vulnerable.

If OpenSSL says the group is unknown, your OpenSSL is too old to ask for it. The test is not valid. Run `openssl version`. You need 3.5 or newer.

Clients that do not know ML-KEM still get a normal TLS 1.3 handshake. That older handshake keeps the site reachable. You cannot turn it off on Vercel. A later break of X25519 can expose sessions from those clients.

The certificate is a separate check. Run this command.

```bash
echo | openssl s_client -connect trofin.me:443 -servername trofin.me -showcerts 2>/dev/null | openssl x509 -noout -text | grep -E "Public-Key:|Signature Algorithm:|Issuer:"
```

Read `Public-Key` and `Signature Algorithm` on the site certificate. `2048 bit` and `sha256WithRSAEncryption` mean the certificate is RSA-2048. The `Issuer` line names who signed it. A current run shows Let's Encrypt. Breaking that certificate key would let someone pretend to be the site while the key is still trusted. Breaking the key that signed the certificate would do the same. Neither break unlocks old sessions that used `X25519MLKEM768`. Vercel issues this certificate and rotates it. You cannot pick the certificate type on this plan. Custom certificates are Enterprise only. Vercel does not offer a post-quantum certificate.

## Font-awesome:

- If you need to use font-aweme you'll have to use these package versions

```
"@fortawesome/fontawesome-svg-core": "^1.2.32"
"@fortawesome/vue-fontawesome": "^3.0.0-3"
```

- Follow the config from [here](https://www.npmjs.com/package/@fortawesome/vue-fontawesome)
- How to use in code:

```
<fa icon="user-secret" />
<fa :icon="['fab', 'twitter']" :class="fa-3x" />
```

## Add meta tags

- Check out `main.js` and `meta_tag.js` files

## Git lfs

Vercel does not work with git lfs. Git lfs Removed.

```
// Check tracked files
git lfs ls-files

// Fetch all images
git lfs fetch --all
git lfs pull

// Push all images
git lfs push --all
```
