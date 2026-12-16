# 2027 Coupon Book landing page

Sales landing page for the Classic Rock 107.9 and 93.3 myFM 2027 Coupon Book. It is a static site: one `index.html` and an `img/` folder. There is no build step.

## Files

```
index.html          the page (HTML, CSS and JavaScript in one file)
img/pages/          the 12 coupon book pages used in the flip-through book
img/logos/          the business logos in the scrolling strip
img/classicrock.png station logos
img/myfm.png
img/favicon.png     browser tab icon
img/social.jpg      preview image for links shared on social media
.nojekyll           tells GitHub Pages to serve the files as they are
```

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `coupon-book-2027`.
2. Upload everything in this folder to the repository's root, `.nojekyll` included. You can drag the files onto the repository page and commit them.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Then choose the **main** branch and the **/ (root)** folder, and save.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/coupon-book-2027/`.

To use your own domain, such as `couponbook.yourstation.com`, enter it under **Settings → Pages → Custom domain** and add the DNS record GitHub shows you.

## Settings

The settings are at the top of the `<script>` near the end of `index.html`:

```js
const WEB3FORMS_KEY = "YOUR-WEB3FORMS-ACCESS-KEY"; // from web3forms.com
const YOUTUBE_ID = "OnKbOo24OQM";                 // the success story video
const FIRST_DRAW = new Date("2027-02-01T00:00:00-05:00");
```

- **WEB3FORMS_KEY:** get a free access key at web3forms.com with the email address that should receive orders. Until you add one, the form says it isn't connected yet. Each submission arrives with the business name and the chosen book in the subject line.
- **YOUTUBE_ID:** to change the video, use the part after `youtu.be/` or `watch?v=`.
- **FIRST_DRAW:** the date the countdown runs to. Once it passes, the countdown changes to a "monthly draws are underway" message.

## Updating content

- **New coupon pages:** replace the JPGs in `img/pages/` and keep the names `p-01.jpg` to `p-12.jpg`.
- **Logos:** add PNGs to `img/logos/`, then add a line for each to the `LOGOS` list in `index.html`.

## Social preview

The `og:image` tag uses a relative path. Some social networks need a full web address. Once you know the site's address, change `content="img/social.jpg"` to the full address, for example `https://YOUR-USERNAME.github.io/coupon-book-2027/img/social.jpg`.
