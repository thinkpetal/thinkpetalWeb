# ThinkPetal static website

A responsive static website made with HTML, CSS, and vanilla JavaScript. No server, framework, dependencies, contact-form backend, or analytics are required. The contact links open the visitor’s email or phone app.

## Preview locally

Open `index.html` in a browser. Or open PowerShell in this folder and run:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000`. If the Python launcher is unavailable, install Python or use Visual Studio Code’s Live Server extension.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the contents of this folder. Keep `index.html` at the repository root.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, and save.
4. Wait for deployment. GitHub displays the published URL in **Settings → Pages**. Test it before connecting a custom domain.

## Connect a GoDaddy domain

The supplied brief mentions `thinkpetal.com`, but says to confirm the domain. Confirm the exact domain and account access first. In GitHub **Settings → Pages**, enter the confirmed domain under **Custom domain** and save. Follow the DNS values GitHub displays. GitHub Pages commonly uses:

- Apex/root (`@`): `A` records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
- Optional IPv6 `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, and `2606:50c0:8003::153`.
- `www`: a `CNAME` pointing to the GitHub Pages hostname shown in your Pages settings (typically `OWNER.github.io`, without a repository path).

In GoDaddy **DNS Management**, remove conflicting records for the same host and enter the records GitHub instructs you to use. DNS changes may take time to propagate. When the domain resolves, enable **Enforce HTTPS** in GitHub Pages settings. Do not change nameservers unless you intend to move all DNS hosting away from GoDaddy.

See GitHub’s current documentation: [Managing a custom domain](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site) and [Verifying your custom domain](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages).

## Before launch

- Confirm the legal/trading name, domain, and phone number.
- Verify service descriptions and founder biography/credentials.
- Replace or remove the clearly labeled founder portrait placeholder.
- Confirm permission before naming clients, affiliations, awards, or displaying logos; none are claimed on this site.
- Add a canonical URL, social preview image, privacy notice, or legal pages only once approved and available.
- Test navigation and contact links on mobile and desktop.
