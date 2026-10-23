<img src="https://raw.githubusercontent.com/selldone/storefront/main/_docs/images/banner-storefront-app.jpg" alt="Selldone Storefront" width="100%">

# Selldone Storefront documentation

Welcome to the documentation of **Selldone Storefront**, the official open-source Vue 3 storefront for
[Selldone®](https://selldone.com) shops. It is a ready-to-build web app that covers the whole customer journey,
from landing pages to checkout, and the starting point for building your own **Layout**: a custom storefront that
runs on Selldone's infrastructure while you own every pixel of the frontend.

You build the frontend; Selldone runs the backend (products, orders, payments, shipping, customers, hosting, CDN
and SSL). No backend code is required.

## Start here

| If you want to… | Read |
|---|---|
| Run the storefront on your computer in minutes | [Start & Build Storefront](Start-&-Build-Storefront) |
| Install Node.js and Yarn first | [Setting Up Development Environment](Setting-Up-Development-Environment) |
| Point the storefront at your own shop and brand | [Configuration](Configuration) |
| Understand folders and naming | [Project Structure](Project-Structure) |
| Test your code on a real, live website | [Develop on Live Website](Develop-on-Live-Website) |
| Publish your Layout or host it yourself | [Deploy & Hosting](Deploy-&-Hosting) |
| Let an AI coding agent redesign the storefront | [Customize with AI Agents](Customize-with-AI-Agents) |
| Translate or localize the storefront | [Storefront Translation](Storefront-Translation) |
| Plan a project and hire a Vue developer | [Hiring Guide](Hiring-Dev-Guide-for-Custom-Storefront-Creation-with-Vue.js-and-Selldone) |
| Find answers to common problems | [FAQ](FAQ) |

## From zero to deployed

![From zero to deployed: a Layout's lifecycle](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/flow-chart-of-layout-zero-to-deploy.png)

1. **Clone** the project and run `setup` to fetch the Selldone modules.
2. **Develop** locally against a live sample shop, or attach your dev server to a live website.
3. **Customize** pages, components and design to match the brand.
4. **Deploy** with the [Selldone CLI](https://github.com/selldone/cli) (`selldone`) and manage versions in the
   [developer panel](https://selldone.com/developer/layouts).

## What's inside

- **Pages:** landing, listing and filters, product, comparison, basket and checkout, customer panel, blog,
  community, map, FAQ, POS and more.
- **Modules** (Git submodules): [Core](https://github.com/selldone/core),
  [Storefront SDK](https://github.com/selldone/storefront-sdk), [Components](https://github.com/selldone/components),
  [Community SDK](https://github.com/selldone/community-sdk), [Page Builder](https://github.com/selldone/pagebuilder)
  and [Translate](https://github.com/selldone/translate).
- **Stack:** Vue 3, Vite, Vuetify, Vue Router, Vuex and TypeScript.

## How it fits in the ecosystem

<a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>

The Storefront sits at the top of the Selldone open-source stack and combines all the lower layers into one app.

## Related projects

- [Selldone CLI](https://github.com/selldone/cli/wiki): deploy this storefront as a Layout.
- [Storefront SDK](https://github.com/selldone/storefront-sdk/wiki): build a storefront from scratch in any framework.
- [Components](https://github.com/selldone/components/wiki): the UI library this project is built on.
- [Page Builder](https://github.com/selldone/pagebuilder/wiki): landing pages rendered by the storefront.
- [Storefront Playground](https://github.com/selldone/storefront-playground/wiki): the smallest working SDK example.

## Get a free shop

You need a Selldone shop to develop against your own data. Registration is free for life, with no credit card
required: [create your shop](https://selldone.com/onboarding).
