# Deploy & Hosting

On Selldone a custom storefront is called a **Layout**. You can publish your Layout on Selldone (serverless), or
host the web app yourself. Both options are fully white-label, so your brand stays front and center.

> Enterprise license holders can fully white-label their website. Everyone else must keep Selldone's name and link
> as required by the license.

## Option 1: Publish on Selldone with the CLI (recommended)

1. Set a unique `package` id, a `name` and a new `version` in `manifest.json`
   (see [Configuration](Configuration#manifest-manifestjson)).
2. Install the [Selldone CLI](https://github.com/selldone/cli):

   ```shell
   npm install -g selldone-cli
   ```

3. Run it from the project folder and choose **Deploy**:

   ```shell
   selldone
   ```

   The CLI signs you in with OAuth2, builds the project, packages the build as a ZIP and uploads it as a new version
   of your Layout.

   ![Running the selldone command](https://raw.githubusercontent.com/selldone/storefront/main/_docs/images/shell-selldone-command.png)

4. Manage your Layouts and versions in the developer panel:
   [selldone.com/developer/layouts](https://selldone.com/developer/layouts).

Selldone takes care of hosting, domains, SSL certificates and the CDN. Full CLI documentation:
[Selldone CLI wiki](https://github.com/selldone/cli/wiki).

## Build SaaS products with the Selldone SDK

The Selldone SDK lets you build many kinds of SaaS products without writing backend code. For example: a
subscription-based marketing analysis tool that lets users sell content through a UI tailored to their market, or a
platform where entrepreneurs sell training courses on their own domain behind your paywall, all powered by Selldone.

### Case study 1: Self-hosting your web app (on your server)

Say you build a SaaS platform where market analysts sell their signals and content on their own domains:

1. **Develop the storefront Layout** with Selldone Components and SDKs (this project).
2. **Develop your company site** with a home page and onboarding.
3. **Implement monetization:** set up subscription plans with a payment provider (such as Stripe), sell
   subscriptions and host your web app.
4. **Grow:** users subscribe to your service, connect their Selldone shops and start offering their services.

![Self-hosted app strategy](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/selldone-saas-hosting-strategies-1.jpg)

You bill customers directly and can offer extra features, but you also manage domains and SSL certificates on your
backend.

### Case study 2: Hosting your web app on Selldone (serverless)

1. **Develop the storefront Layout** with Selldone Components and SDKs (this project).
2. **Become a Selldone developer:** sign up as a SaaS provider and complete verification.
3. **Publish:** deploy the Layout on Selldone and sell it with a one-time price or a subscription, or offer it free.

![Serverless app strategy](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/selldone-saas-hosting-strategies-2.jpg)

Your job is the frontend experience. Selldone handles domains, SSL certificates and hosting.

## Monetization

You can earn income by building storefronts for specific verticals and publishing them on Selldone, either as a
one-time purchase or as a subscription. For example, a storefront designed for influencers can be offered as a
monthly subscription to influencers who sell on Selldone.

## Next steps

- [Selldone CLI wiki](https://github.com/selldone/cli/wiki)
- [Customize with AI Agents](Customize-with-AI-Agents)
- [FAQ](FAQ)
