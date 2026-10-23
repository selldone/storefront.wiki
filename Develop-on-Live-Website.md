# Develop on Live Website

Instead of only testing on `localhost`, you can attach your local development server to a **live Selldone website**
(for example `https://bigmart.me/`). The live site then loads your local code, with real data, real domain and real
integrations, and every change you save appears immediately. No backend code is needed.

Detailed article: [How to develop a storefront on a live website with live updates (Vue + Vite + Selldone)](https://pajuhaan.medium.com/how-to-develop-a-storefront-on-a-live-website-with-live-updates-vue-vite-selldone-55099a330911)

## Prerequisites

- The project runs locally (see [Start & Build Storefront](Start-&-Build-Storefront)).
- You can sign in to the live website you want to test on.

## Steps

1. **Start the development server.** In the project folder run `yarn serve` (or `npm run serve`). It usually runs at
   `localhost:8080`.
2. **Open the live website** in your browser, for example [https://bigmart.me/](https://bigmart.me/).
3. **Open the development sidebar** by pressing <kbd>Ctrl</kbd> + <kbd>D</kbd>.

   ![Live website development sidebar](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/dev-live.png)

4. **Open the settings** with the **Settings** button in the top-right corner of the sidebar.
5. **Enter your dev server** in the **Dev Server** field, for example `localhost:8080`, then click **Save**.
6. **Test.** The live website now runs your local code. Edit, save and watch the page update.

## Important notes

- Keep your local dev server running while you test on the live website.
- Changes you make on your local dev server are reflected on the live website during this testing phase.

## Troubleshooting

- **Nothing changes:** check the dev server URL and port, and that the server is running.
- **Blocked or insecure content:** if the live site is HTTPS, run the dev server over HTTPS
  (`VITE_APP_DEV_SERVER_HTTPS=TRUE`) and accept the local certificate once.
- **Network errors:** make sure firewalls or proxies allow the browser to reach your local server.

## Next steps

- [Deploy & Hosting](Deploy-&-Hosting)
- [FAQ](FAQ)
