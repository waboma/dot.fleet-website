# dot.fleet website – DigitalOcean deployment guide

A one-page static website (English/Swahili). Bookings and fleet quotes open WhatsApp
with a pre-filled message, so there is no server, database or payment system to run.
It fits DigitalOcean App Platform's **free tier** (static sites).

## Files

```
index.html          the whole site (text, styles, script)
img/logo-navy.png   full logo on navy (header and footer)
img/icon-navy.png   icon on navy (hero badge)
img/icon-512.png    icon for phone home screens and link previews
img/favicon.png     browser tab icon
```

## Step 1 – Set your WhatsApp number (required)

Open `index.html` in any text editor (Notepad works) and find these two lines near the bottom:

```js
const WHATSAPP = '255700000000';
const EMAIL = '';
```

- WHATSAPP: write 255 and then the number without its first 0.
  Example: 0754 123 456 becomes `'255754123456'`.
- EMAIL: optional, e.g. `'info@dotfleet.co.tz'`. Leave it as `''` to hide the email line.

Save the file. Test it by double-clicking `index.html` and pressing "Book on WhatsApp".
It should open a chat with your number.

## Step 2 – Put the files on GitHub (free)

The DigitalOcean free tier deploys from GitHub or GitLab.

1. Create a free account at github.com.
2. Click **New repository** and name it `dotfleet-website`. It can be Private.
3. Click **uploading an existing file**, drag in `index.html`, `README.md` and the
   `img` folder, then click **Commit changes**.

## Step 3 – Create the app on DigitalOcean

1. Sign up at digitalocean.com. A Visa/Mastercard or PayPal is needed to verify the
   account, but the static site tier costs $0.
2. Go to **Create → App Platform**. Choose **GitHub**, authorise it, and pick the
   `dotfleet-website` repository, branch `main`.
3. DigitalOcean should detect a **Static Site**. If it suggests a paid "Web Service",
   change the component type to **Static Site**. Leave the build command empty and the
   output directory as `/`.
4. Pick a region (Frankfurt or London are closest to Tanzania) and check the plan
   says **Free** / $0.00.
5. Click **Create Resources**. After 1–3 minutes you get a link like
   `https://dotfleet-xxxxx.ondigitalocean.app`.

## Step 4 – Use your own domain (optional)

1. Buy a domain such as `dotfleet.co.tz` from a .tz registrar.
2. In the app, open **Settings → Domains → Add Domain** and follow the DNS instructions
   (add a CNAME record at your registrar). HTTPS is set up automatically.

## Updating the site later

Edit the file on GitHub (or upload a new version). DigitalOcean redeploys automatically
within a minute or two.

## Good to know

- The free tier includes 1 GiB of outbound data a month. This site is about 175 KB per
  first visit, roughly 5,000 visits a month. Repeat visits use the browser cache.
- Customer payments: for now use your Lipa Namba / mobile money (shown in the footer).
  Online payment through Snippe needs a small backend and is planned for the app phase.
