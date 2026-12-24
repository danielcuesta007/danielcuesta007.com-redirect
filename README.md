# danielcuesta007.com redirect

Sends `danielcuesta007.com` to `www.danielcuesta007.com`, keeping the path. GitHub Pages serves it and renews the certificate.

The site itself runs on Cloudflare Pages at the `www` address. Cloudflare can only serve the bare domain when it also runs the domain's DNS, and this domain's DNS is still at Wix, so the bare domain is answered here.

- `index.html` handles the home page.
- `404.html` handles every other path.
- `CNAME` names the domain. Do not remove it.

No dependencies and no build step. Keep this repo for as long as any DNS record points the domain at GitHub Pages.
