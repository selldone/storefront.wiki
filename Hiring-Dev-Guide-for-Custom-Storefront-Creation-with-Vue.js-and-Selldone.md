# Hiring Guide: Custom Storefront with Vue.js and Selldone

A practical plan for business owners and product managers who want a custom storefront: define what you need,
design it, hire the right Vue developer, develop locally and deploy.

## 1. Define the Storefront Requirements
**Objective:** Begin by clarifying what your website should embody. Consider the specific needs and features of your layout. If, for instance, you're building a subscription-based membership site, concentrate on optimizing the appearance and functionality related to subscriptions. This focus allows you to disregard unnecessary elements like handling physical, virtual, file, and service product types and orders.


**Key Actions:**
- Determine the core features and functions your storefront must have.
- Prioritize elements that align with your business model, such as subscription management for membership sites.
- Document these requirements clearly to guide the development process.

**▼ Sample note**

```
Target Audience: Individuals aged 25 to 50 years old, likely shopping for unique and thoughtful gifts.
Core Features and Functions:
•	Simple Navigation: Ensure the website is easy to navigate, allowing customers to find and purchase subscription boxes with minimal clicks.
•	Home Page Item Selection: Enable customers to view and select subscription boxes directly from the home page. This feature should be prominent and intuitive.
•	Focus on Gifts and Chocolates: Clearly categorize and describe each box's contents and themes, emphasizing their suitability for various ceremonies and celebrations.
•	Large, Readable Fonts: Use large, clear fonts throughout the site to ensure that all text is easily readable, catering to a broad age range and enhancing user experience.
•	Subscription Period Options: Offer a variety of subscription periods, including weekly, monthly, and yearly options. Each option should be clearly explained in terms of cost, contents, and delivery schedules.
•	Visual Appeal: Incorporate high-quality images of the boxes and their contents, providing a visual taste of what customers will receive. These images should reflect the quality and allure of the products.
•	Customer Testimonials: Feature reviews or testimonials from customers to build trust and provide real-world insights into the subscription experience.
•	Secure Checkout: Implement a straightforward, secure checkout process with clear pricing, including any shipping costs or additional fees.
Detailed Requirements:
•	Homepage Layout: Design the homepage to immediately showcase the range of subscription boxes. Include sections for best sellers, new arrivals, and categories based on occasions or themes.
•	Box Customization: Allow customers to personalize their subscription boxes by selecting preferences or adding special notes, enhancing the gift-giving experience.
•	Mobile Responsiveness: Ensure the website is fully responsive and provides a seamless experience on both desktop and mobile devices.
•	Customer Support: Provide easy access to customer support for inquiries about subscriptions, delivery, or products.

```

## 2. Design the Storefront
**Objective:** Before coding begins, create a comprehensive design for your website using UI design tools. Focus on essential pages that form the backbone of your online presence.

**Essential Pages:**
- **Home Page:** The first impression of your store.
- **Product Listing Page (Category Pages):** Where customers browse your products.
- **Product Page:** Detailed view of individual items.

**Recommended UI Design Tools:**
- Adobe XD
- Sketch
- Figma
- InVision


**Key Actions:**
- Sketch out the user journey and how each page interacts with others.
- Design a user interface that is intuitive and aligns with your brand.
- Ensure the designs are responsive and adaptable to different screen sizes.

**▼ Sample design**

![](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/subscription-box-sample-design.jpg)


## 3. Hiring a Vue Developer
**Objective:** Seek out a skilled Vue developer with a solid understanding of Vue.js and its ecosystem. The right candidate should have at least two years of experience and familiarity with component-based architecture.

**Considerations:**
- Prior experience with Vuetify or similar Vue UI libraries is a plus.
- The developer should be able to either start from scratch using the [Storefront SDK](https://github.com/selldone/storefront-sdk) or leverage the full [Storefront Project](https://github.com/selldone/storefront) for a head start.

**Key Actions:**
- Verify the developer's understanding of Vue.js and its core principles.
- Review their portfolio for similar projects.
- Discuss their approach to using the Storefront SDK or full project as a base.


**▼ IDE - I use IntelliJ**

![](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/selldone-vue-development-ide.png)



## 4. Local Development
**Objective:** The developer should begin building the storefront on a local machine. This allows for rapid testing and iteration without affecting the live site.

**Development Steps:**
- Clone the [Storefront Project](https://github.com/selldone/storefront).
- Configure the environment by setting up the `.env` file as per the [Start & Build Storefront guide](https://github.com/selldone/storefront/wiki/Start-&-Build-Storefront).
- Optionally, develop directly on a live domain for full functionality, as guided [here](https://github.com/selldone/storefront/wiki/Develop-on-Live-Website).

**Key Actions:**
- Regularly test features as they are developed.
- Ensure the local development environment mirrors the production setup as closely as possible.

**▼ Test on local**

![](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/yarn-serve.png)

**▼ Test on Live Domain**

![](https://raw.githubusercontent.com/selldone/storefront/main/_docs/wiki/dev-live.png)

## 5. Deployment
**Objective:** Once development is complete, deploy the project to either Selldone or a self-hosted server.

**Deployment Options:**
- **Selldone Deployment:** Follow the [deployment and hosting guide](https://github.com/selldone/storefront/wiki/Deploy-&-Hosting) for Selldone to ensure a smooth transition.
- **Self-hosted servers:** see the self-hosting case study in [Deploy & Hosting](https://github.com/selldone/storefront/wiki/Deploy-&-Hosting).

**Key Actions:**
- Perform thorough testing before deployment to ensure all features work as intended.
- Monitor the storefront closely post-deployment to quickly address any issues.



By following these steps, you'll be well on your way to launching a custom storefront that leverages the power of Vue.js and integrates seamlessly with Selldone's commerce functionality. Remember, continuous testing and iteration are key to maintaining a successful online presence.

## Next steps

- [Start & Build Storefront](Start-&-Build-Storefront)
- [Develop on Live Website](Develop-on-Live-Website)
- [Deploy & Hosting](Deploy-&-Hosting)
