# Start & Build Storefront

This guide takes you from an empty folder to a running Selldone storefront that shows live data from a real shop.
It takes about five minutes.

> **Video guide:** [Getting started with the Storefront project](https://youtu.be/UBwjxznQz0U)

## Step 0: Prepare your computer

You need **Node.js** (LTS), **Git** and a package manager (**Yarn** or **npm**). If you don't have them yet, follow
[Setting Up Development Environment](Setting-Up-Development-Environment).

## Step 1: Clone the project

```shell
gh repo clone selldone/storefront
cd storefront
```

No GitHub CLI? Use `git clone https://github.com/selldone/storefront.git` instead.

## Step 2: Install the Selldone modules and packages

The storefront uses the Selldone modules (Core, Storefront SDK, Components, Community SDK, Page Builder and
Translate) as Git submodules. The `setup` script fetches them; then you install the remaining packages.

With Yarn:

```shell
yarn setup
yarn install --force
```

With npm:

```shell
npm run setup
npm install --force
```

![Running the setup script](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/shell-run-setup.png)

## Step 3: Start the development server

```shell
yarn serve        # or: npm run serve
```

Open the address printed in the terminal, for example `http://localhost:8080/`.

![Development server running](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/yarn-serve.png)

> **HTTPS certificate warning.** When the dev server runs over HTTPS (`VITE_APP_DEV_SERVER_HTTPS=TRUE`), your
> browser may show a certificate error for the local certificate. Accept the certificate manually to continue
> (in Firefox: *Advanced → Accept the risk and continue*).

## Step 4: Point it at your shop

By default the project loads the sample shop `toysworld`. To use your own shop, edit `.env`:

| Variable | Description | Example |
|---|---|---|
| `VITE_APP_SAMPLE_SHOP_NAME` | Your Selldone shop name, in the format `my-shop-name`. | `toysworld` |
| `VITE_APP_SAMPLE_SHOP_CUSTOM_HOME` | First page: `blog`, `avocado`, `hyper`, `community`, `shop`, `map`, a landing page ID, or `null`. | `3001` |
| `VITE_APP_DEV_SERVER_HOST` | Host name of the dev server. | `localhost` |
| `VITE_APP_DEV_SERVER_PORT` | Port of the dev server. | `8080` |
| `VITE_APP_DEV_SERVER_HTTPS` | Serve over HTTPS (`TRUE` or `FALSE`). | `FALSE` |

Restart the dev server after changing `.env`. All variables, theme colors and `index.html` meta tags are explained
in [Configuration](Configuration).

## Step 5: Name your Layout

Before you publish, open `manifest.json` and give your Layout a unique `package` id and a `name`. Increase
`version` every time you deploy. See [Configuration → Manifest](Configuration#manifest-manifestjson).

## Keep the modules up to date

```shell
git submodule update --init --recursive --remote
```

## Next steps

- [Project Structure](Project-Structure): find your way around the code.
- [Develop on Live Website](Develop-on-Live-Website): test your code on a real domain.
- [Deploy & Hosting](Deploy-&-Hosting): publish your Layout with the Selldone CLI.
- [FAQ](FAQ): fix common setup problems.
