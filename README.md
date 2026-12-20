# lupine-template-cms-starter

A site made in a designer (lupine.cms), with data and flows, and the same pages as an app for iOS, Android, macOS and Windows. Made with [Lupine.js](https://github.com/uuware/lupine.js)

<!-- screenshots macos=3 web=/en/,/en/articles ios=1,4 android=2,5 -->
<table>
  <tr><th>macOS</th><th colspan="2">Web</th></tr>
  <tr><td><a href="apps/lupine-template-cms-starter/docs/macos-3-article.png"><img src="apps/lupine-template-cms-starter/docs/macos-3-article.png" width="253" alt="macOS"></a></td><td><a href="apps/lupine-template-cms-starter/docs/web-1.png"><img src="apps/lupine-template-cms-starter/docs/web-1.png" width="253" alt="Web"></a></td><td><a href="apps/lupine-template-cms-starter/docs/web-2.png"><img src="apps/lupine-template-cms-starter/docs/web-2.png" width="253" alt="Web"></a></td></tr>
</table>
<table>
  <tr><th colspan="2">iOS</th><th colspan="2">Android</th></tr>
  <tr><td><a href="apps/lupine-template-cms-starter/docs/ios-1-home.png"><img src="apps/lupine-template-cms-starter/docs/ios-1-home.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-cms-starter/docs/ios-4-contact-errors.png"><img src="apps/lupine-template-cms-starter/docs/ios-4-contact-errors.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-cms-starter/docs/android-2-articles.png"><img src="apps/lupine-template-cms-starter/docs/android-2-articles.png" width="183" alt="Android"></a></td><td><a href="apps/lupine-template-cms-starter/docs/android-5-contact-sent.png"><img src="apps/lupine-template-cms-starter/docs/android-5-contact-sent.png" width="183" alt="Android"></a></td></tr>
</table>
<!-- /screenshots -->

## A new project from it

```bash
npx create-lupine@latest my-site
# choose cms-starter
```

## Or this repository

```bash
npm install
cp .env-sample .env                                   # then fill in the keys (CRYPTO_KEY ...)
npm run dev                                           # the site, http://localhost:11080
npm run native -- macos   --app=lupine-template-cms-starter --run
npm run native -- ios     --app=lupine-template-cms-starter --run
npm run native -- android --app=lupine-template-cms-starter --run
npm run native -- windows --app=lupine-template-cms-starter --run
npm run native -- test macos --app=lupine-template-cms-starter            # its tests
npm run native -- android --app=lupine-template-cms-starter --release --env=.env.mobile   # for the stores: WEB.API_BASE_URL of .env.mobile
```

Read `apps/lupine-template-cms-starter/README.md` for the first start (the keys of `.env`; the starter site is made at the first request) and where each part is; the pages are made at `/admin`, Site › Pages. The apps for phones and desktops need their tools (Xcode, Android Studio, Visual Studio): `npx lupine-native doctor` tells what is missing. See [Getting started](https://uuware.github.io/lupine.js/en/native/started).

## GitHub Pages

The pages that visitors see, as files: with `npm run dev` running, `npm run update-docs` asks the site for its published pages (from the home page in each language, and the pages they link to) and writes them to `docs/`; in the settings of the repository, Pages from the `docs` folder of the branch. In a repository of another name, change `--base=/lupine-template-cms-starter` of the script. The same is in the admin: Site › Pages › Export as a static site (a zip). Forms and sign-in need the server: on GitHub Pages they show what they showed at the export.

---

Powered by [Lupine.js](https://github.com/uuware/lupine.js). If you find it helpful, a star on [GitHub](https://github.com/uuware/lupine.js) is always appreciated ⭐️
