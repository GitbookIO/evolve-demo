---
description: >-
  Payments, identity, and platform infrastructure — built for businesses that
  scale.
icon: house
cover:
  light: .gitbook/assets/Welcome.png
  dark: .gitbook/assets/Welcome-dark.png
coverY: 0
layout:
  width: wide
  cover:
    visible: true
    size: hero
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# Welcome to Evolve Payments

{% columns %}
{% column width="50%" %}
Take payments, verify customers, and run a marketplace — all on one platform. Evolve is the financial infrastructure for modern businesses, used by thousands of teams from early-stage startups to global enterprises.

Whether you're accepting your first card payment, onboarding sellers across multiple countries, or verifying identities at scale, these docs walk you through every step. You'll find product guides, step-by-step tutorials, and a complete API reference, so you can go from test mode to production with confidence.

Every Evolve account starts in test mode, so you can build and try your full integration without moving real money. Test mode works exactly like live mode: you can create payments, trigger webhooks, simulate declines and disputes, and run identity checks against sample documents. When you're ready, switch to live mode with the same code. Only your API keys change.

If you're not sure where to begin, start with the product that matches your first goal. Then come back here to explore the rest of the platform as your needs grow. If you get stuck, the Evolve Assistant can answer questions using these docs, our Help Center, and community discussions. It links to the source for every answer, so you can read more.

<button type="button" class="button primary" data-action="ask" data-icon="gitbook-assistant">Ask the Evolve docs</button>

<button type="button" class="button secondary" data-action="ask" data-query="How do I take my first payment?" data-icon="rocket">First payment</button> <button type="button" class="button secondary" data-action="ask" data-query="How do I verify a customer&#x27;s identity?" data-icon="id-card">Verification</button> <button type="button" class="button secondary" data-action="ask" data-query="How do I onboard sellers on a marketplace?" data-icon="circles-overlap">Marketplace</button>
{% endcolumn %}

{% column width="50%" %}
{% hint style="success" icon="gitbook" %}
**A note from GitBook**

This site is a demo of GitBook's enterprise features applied to a fictional fintech, **Evolve**. It shows what a real customer-facing docs site looks like end-to-end — adaptive content, OpenAPI variants, the AI Assistant with Connections, change-request workflows, hidden pages with public/authenticated flips, and more.

{% if !visitor.claims.unsigned.persona %}
Try a persona to see adaptive content in action across the site:

<a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=prospect" class="button secondary" data-icon="bag-shopping">Prospect</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=new&#x26;visitor.plan=starter" class="button secondary" data-icon="seedling">New user</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=existing&#x26;visitor.plan=growth" class="button secondary" data-icon="rocket">Migrator</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=partner&#x26;visitor.plan=enterprise" class="button secondary" data-icon="handshake-angle">Partner</a>
{% endif %}

{% if visitor.claims.unsigned.persona %}
<i class="fa-id-card-clip" style="color:$info;">:id-card-clip:</i> You are currently <code class="expression">visitor.claims.unsigned.persona === "prospect" ? "a prospect user exploring the product" : visitor.claims.unsigned.persona === "new" ? "a new user" : visitor.claims.unsigned.persona === "existing" ? "an existing user" : visitor.claims.unsigned.persona === "partner" ? "a partner" : ""</code><code class="expression">visitor.claims.unsigned.plan ? " on the " + visitor.claims.unsigned.plan.charAt(0).toUpperCase() + visitor.claims.unsigned.plan.slice(1) + " plan" : ""</code>. [<mark style="color:$primary;">Reset</mark>](https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=)
{% endif %}

{% if visitor.claims.unsigned.persona === "prospect" %}
<a class="button primary" data-icon="bag-shopping">Prospect</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=new&#x26;visitor.plan=starter" class="button secondary" data-icon="arrow-right-to-bracket">New user</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=existing&#x26;visitor.plan=growth" class="button secondary" data-icon="rocket">Migrator</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=partner&#x26;visitor.plan=enterprise" class="button secondary" data-icon="handshake-angle">Partner</a>
{% endif %}

{% if visitor.claims.unsigned.persona === "new" %}
<a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=prospect" class="button secondary" data-icon="bag-shopping">Prospect</a> <a class="button primary" data-icon="arrow-right-to-bracket">New user</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=existing&#x26;visitor.plan=growth" class="button secondary" data-icon="rocket">Migrator</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=partner&#x26;plan=enterprise" class="button secondary" data-icon="handshake-angle">Partner</a>
{% endif %}

{% if visitor.claims.unsigned.persona === "existing" %}
<a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=prospect" class="button secondary" data-icon="bag-shopping">Prospect</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=new&#x26;visitor.plan=starter" class="button secondary" data-icon="arrow-right-to-bracket">New user</a> <a class="button primary" data-icon="rocket">Migrator</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=partner&#x26;visitor.plan=enterprise" class="button secondary" data-icon="handshake-angle">Partner</a>
{% endif %}

{% if visitor.claims.unsigned.persona === "partner" %}
<a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=prospect" class="button secondary" data-icon="bag-shopping">Prospect</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=new&#x26;plan=starter" class="button secondary" data-icon="arrow-right-to-bracket">New user</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=existing&#x26;visitor.plan=growth" class="button secondary" data-icon="rocket">Migrator</a> <a class="button primary" data-icon="handshake-angle">Partner</a>
{% endif %}
{% endhint %}
{% endcolumn %}
{% endcolumns %}

{% if visitor.claims.unsigned.persona %}
***

## <i class="fa-sparkle" style="color:$info;">:sparkle:</i> Picked for you
{% endif %}

{% if visitor.claims.unsigned.persona === "prospect" %}
{% hint style="info" icon="store" %}
**Evaluating Evolve?** Use the resources below to get an overview of how to get started.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-cover-dark data-type="image">Cover image (dark)</th></tr></thead><tbody><tr><td><h4><i class="fa-wallet" style="color:$primary;">:wallet:</i></h4></td><td><h4><strong>Payment methods</strong></h4></td><td>Which payment methods Evolve supports, and which ones are available on each plan.</td><td><a href="https://app.gitbook.com/s/w3LlITSOQye8o4wjsQXV/concepts/payment-methods">Payment methods</a></td><td><a href=".gitbook/assets/payment-methods.png">payment-methods.png</a></td><td><a href=".gitbook/assets/payment-methods-dark.png">payment-methods-dark.png</a></td></tr><tr><td><h4><i class="fa-life-ring" style="color:$primary;">:life-ring:</i></h4></td><td><h4><strong>Help Center</strong></h4></td><td>Frequently-asked questions about pricing, going live, and supported countries</td><td><a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/NA4Ikc8fQtsXC5U53xJu/">Troubleshooting</a></td><td><a href=".gitbook/assets/help-center.png">help-center.png</a></td><td><a href=".gitbook/assets/help-center-dark.png">help-center-dark.png</a></td></tr><tr><td><h4><i class="fa-receipt" style="color:$primary;">:receipt:</i></h4></td><td><h4><strong>Fees and pricing</strong></h4></td><td>What each plan costs, what's included, and how fees show up in your settlements.</td><td><a href="https://app.gitbook.com/s/w3LlITSOQye8o4wjsQXV/concepts/fees-and-pricing">Fees and pricing</a></td><td><a href=".gitbook/assets/fees-pricing.png">fees-pricing.png</a></td><td><a href=".gitbook/assets/fees-pricing-dark.png">fees-pricing-dark.png</a></td></tr></tbody></table>
{% endif %}

{% if visitor.claims.unsigned.persona === "new" %}
{% hint style="info" icon="hand-wave" %}
**Welcome to Evolve.** Start with these — get to a working test charge fast, then explore the things every new account does first.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-cover-dark data-type="image">Cover image (dark)</th></tr></thead><tbody><tr><td><h4><i class="fa-rocket" style="color:$primary;">:rocket:</i></h4></td><td><h4><strong>Take your first payment</strong></h4></td><td>Five-minute test charge from the dashboard. No integration required.</td><td><a href="https://app.gitbook.com/s/w3LlITSOQye8o4wjsQXV/quickstart/accept-your-first-payment">Accept your first payment</a></td><td><a href=".gitbook/assets/first-payment.png">first-payment.png</a></td><td><a href=".gitbook/assets/first-payment-dark.png">first-payment-dark.png</a></td></tr><tr><td><h4><i class="fa-key" style="color:$primary;">:key:</i></h4></td><td><h4><strong>Developer Quickstart</strong></h4></td><td>The same flow with a real API call, in Node, Python, Go, or Ruby.</td><td><a href="https://app.gitbook.com/s/Si95BtOt1VRLWjT7A67V/getting-started/quickstart">Quickstart</a></td><td><a href=".gitbook/assets/dev-quickstart.png">dev-quickstart.png</a></td><td><a href=".gitbook/assets/dev-quickstart-dark.png">dev-quickstart-dark.png</a></td></tr><tr><td><h4><i class="fa-graduation-cap" style="color:$primary;">:graduation-cap:</i></h4></td><td><h4><strong>Tutorials</strong></h4></td><td>15 step-by-step builds for the most-asked-about workflows.</td><td><a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Nankrp40VchJsUblU6h6/">Tutorials</a></td><td><a href=".gitbook/assets/tutorials.png">tutorials.png</a></td><td><a href=".gitbook/assets/tutorials-dark.png">tutorials-dark.png</a></td></tr></tbody></table>
{% endif %}

{% if visitor.claims.unsigned.persona === "existing" %}
{% hint style="info" icon="arrows-left-right" %}
**Migrating from Stripe?** Most concepts map cleanly. Start with the migration tutorial — most teams complete in 2–6 weeks of calendar time.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover-dark data-type="image">Cover image (dark)</th></tr></thead><tbody><tr><td><h4><i class="fa-arrows-left-right" style="color:$primary;">:arrows-left-right:</i></h4></td><td><h4><strong>Migrate from Stripe</strong></h4></td><td>Field mapping, parallel-run pattern, and the cutover checklist.</td><td><a href=".gitbook/assets/migrate.png">migrate.png</a></td><td><a href="https://app.gitbook.com/s/Nankrp40VchJsUblU6h6/build-common-payment-flows/migrate-from-stripe">Migrate from Stripe</a></td><td><a href=".gitbook/assets/migrate-dark.png">migrate-dark.png</a></td></tr><tr><td><h4><i class="fa-bookmark" style="color:$primary;">:bookmark:</i></h4></td><td><h4><strong>Save cards for repeat customers</strong></h4></td><td>Network tokens, mandates, account updater — and how Stripe Customers map.</td><td><a href=".gitbook/assets/save-cards.png">save-cards.png</a></td><td><a href="https://app.gitbook.com/s/Nankrp40VchJsUblU6h6/build-common-payment-flows/save-cards">Save cards for repeat customers</a></td><td><a href=".gitbook/assets/save-cards-dark.png">save-cards-dark.png</a></td></tr><tr><td><h4><i class="fa-arrows-rotate" style="color:$primary;">:arrows-rotate:</i></h4></td><td><h4><strong>Subscription billing</strong></h4></td><td>Recurring billing, mandates, retries, dunning — direct port from Stripe Subscriptions.</td><td><a href=".gitbook/assets/subscription.png">subscription.png</a></td><td><a href="https://app.gitbook.com/s/Nankrp40VchJsUblU6h6/build-common-payment-flows/subscription-billing">Build a subscription billing system</a></td><td><a href=".gitbook/assets/subscription-dark.png">subscription-dark.png</a></td></tr></tbody></table>
{% endif %}

{% if visitor.claims.unsigned.persona === "partner" %}
{% hint style="info" icon="handshake" %}
**Welcome back.** Your portal has deal registration, marketing assets, training, and a direct line to your partner success manager.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover-dark data-type="image">Cover image (dark)</th></tr></thead><tbody><tr><td><h4><i class="fa-handshake-angle" style="color:$primary;">:handshake-angle:</i></h4></td><td><h4><strong>Register a deal</strong></h4></td><td>Protect your commission. Status, protection windows, payout timing.</td><td><a href=".gitbook/assets/register-deal.png">register-deal.png</a></td><td><a href="https://app.gitbook.com/s/R0VawBV5xcQ4exP2PlWS/deal-registration">Deal registration</a></td><td><a href=".gitbook/assets/register-deal-dark.png">register-deal-dark.png</a></td></tr><tr><td><h4><i class="fa-bullhorn" style="color:$primary;">:bullhorn:</i></h4></td><td><h4><strong>Marketing resources</strong></h4></td><td>Logos, brand kit, case studies, co-marketing programs.</td><td><a href=".gitbook/assets/marketing-resources.png">marketing-resources.png</a></td><td><a href="https://app.gitbook.com/s/R0VawBV5xcQ4exP2PlWS/marketing-resources">Marketing resources</a></td><td><a href=".gitbook/assets/marketing-resources-dark.png">marketing-resources-dark.png</a></td></tr><tr><td><h4><i class="fa-graduation-cap" style="color:$primary;">:graduation-cap:</i></h4></td><td><h4><strong>Training</strong></h4></td><td>Three certifications, self-paced courses, monthly live sessions.</td><td><a href=".gitbook/assets/training.png">training.png</a></td><td><a href="https://app.gitbook.com/s/R0VawBV5xcQ4exP2PlWS/training">Training</a></td><td><a href=".gitbook/assets/training-dark.png">training-dark.png</a></td></tr></tbody></table>
{% endif %}

***

## Three products, one platform

Evolve is built as three products that work alone or together. All three share one account, one dashboard, and one API, so the customers you verify with Identity can pay you with Payments. With Connect, the sellers on your platform are onboarded and paid through the same system.

You don't need to adopt everything at once. Many teams start with Payments, add Identity when they need to reduce fraud or meet KYC requirements, and move to Connect when they open their platform to third-party sellers. Because the products share the same data model, nothing you build early needs to be rebuilt later.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover-dark data-type="image">Cover image (dark)</th></tr></thead><tbody><tr><td><h4><i class="fa-credit-card" style="color:$primary;">:credit-card:</i></h4></td><td><h4><strong>Payments</strong></h4></td><td>Accept card and bank-rail payments online and in person. Smart routing sends each transaction down the path most likely to succeed. 3-D Secure, settlement, and built-in reporting keep you compliant and reconciled.</td><td><a href=".gitbook/assets/payments.png">payments.png</a></td><td><a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/w3LlITSOQye8o4wjsQXV/">Payments</a></td><td><a href=".gitbook/assets/payments-dark.png">payments-dark.png</a></td></tr><tr><td><h4><i class="fa-id-card" style="color:$primary;">:id-card:</i></h4></td><td><h4><strong>Identity</strong></h4></td><td>Verify customers and businesses before they transact. Combine document review, selfie liveness, bank account verification, and KYB checks to stop fraud and meet regulatory requirements.</td><td><a href=".gitbook/assets/identity.png">identity.png</a></td><td><a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/w7NRnYZuokE4h1mm2pJB/">Identity</a></td><td><a href=".gitbook/assets/identity-dark.png">identity-dark.png</a></td></tr><tr><td><h4><i class="fa-circles-overlap" style="color:$primary;">:circles-overlap:</i></h4></td><td><h4><strong>Connect</strong></h4></td><td>Embed payments in your software platform or marketplace. Onboard sellers, split payments between parties, and manage payouts. Evolve handles the compliance work behind the scenes.</td><td><a href=".gitbook/assets/connect.png">connect.png</a></td><td><a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Xtfxb7OHGyrdfIsObmnu/">Connect</a></td><td><a href=".gitbook/assets/connect-dark.png">connect-dark.png</a></td></tr></tbody></table>

## For developers

API references, SDKs, and the agent integrations across all three products. Every Evolve product uses the same REST API conventions, authentication model, and webhook format. Once you've integrated one product, adding the others is straightforward.

The API is versioned, so your integration keeps working when we release changes. You choose when to upgrade, and each version comes with a changelog and a migration guide. Every request and response is logged in your dashboard, which makes it easier to debug issues in test mode and in production. Pick where to dive in:

{% columns %}
{% column width="25%" %}
<i class="fa-rocket" style="color:$primary;">:rocket:</i> **Quickstart**

Make your first API call in five minutes. Create a test key, send a request, and see the result in your dashboard.

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Si95BtOt1VRLWjT7A67V/" class="button primary">Quickstart</a>
{% endcolumn %}

{% column width="25%" %}
<i class="fa-key" style="color:$primary;">:key:</i> **Authentication**

Manage API keys, limit access with restricted scopes, and verify webhook signatures to make sure events come from Evolve.

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Si95BtOt1VRLWjT7A67V/" class="button secondary">Authenticated</a>
{% endcolumn %}

{% column width="25%" %}
<i class="fa-cubes" style="color:$primary;">:cubes:</i> **SDKs**

Official, idiomatic libraries for Node, Python, Go, and Ruby, with typed models, automatic retries, and pagination helpers.

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Si95BtOt1VRLWjT7A67V/" class="button secondary">SDKs</a>
{% endcolumn %}

{% column width="25%" %}
<i class="fa-robot" style="color:$primary;">:robot:</i> **AI agents**

Connect AI tools to Evolve with llms.txt and our MCP server. Follow best practices for building agents that take payments safely.

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Si95BtOt1VRLWjT7A67V/" class="button secondary">For AI agents</a>
{% endcolumn %}
{% endcolumns %}

## Learn and explore

Beyond the product docs, these resources help you build common workflows, troubleshoot issues, and connect Evolve to the tools your team already uses.

{% columns %}
{% column width="66.66666666666666%" %}
<i class="fa-compass" style="color:$primary;">:compass:</i> **Guides**

Everything you need to get the most out of the Evolve platform, from your first integration to running at scale. Guides are written for both developers and business teams: some walk through code, and others explain how to configure Evolve from the dashboard with no code at all.

<details open>

<summary><i class="fa-graduation-cap" style="color:$primary;">:graduation-cap:</i> <strong>Tutorials</strong></summary>

Step-by-step builds for common workflows, such as checkout pages, subscriptions, and marketplace payouts. There are 15 tutorials, each with a video walkthrough and sample code you can copy.

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/Nankrp40VchJsUblU6h6/" class="button secondary">Start building</a>

</details>

<details open>

<summary><i class="fa-graduation-cap" style="color:$primary;">:graduation-cap:</i> <strong>Help Center</strong></summary>

Focused answers to common questions about accounts, pricing, payouts, and going live. The Assistant draws on the Help Center, the community forum, and our YouTube channel to answer your questions.

<button type="button" class="button primary" data-action="ask" data-icon="gitbook-assistant">How can we help?</button><a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/NA4Ikc8fQtsXC5U53xJu/" class="button secondary">View all</a>

</details>

<details open>

<summary><i class="fa-puzzle-piece" style="color:$primary;">:puzzle-piece:</i> <strong>Integration guides</strong></summary>

Connect Evolve to Slack, Zapier, Segment, QuickBooks, NetSuite, and more. Sync payment data to your accounting system, send alerts to your team, and automate workflows. More integrations are in active development.

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/MBT3EDUK7DzXmR0k9cje/" class="button secondary">Browse integrations</a>

</details>
{% endcolumn %}

{% column width="33.33333333333334%" %}
#### <i class="fa-clock-rotate-left">:clock-rotate-left:</i> What's new

Our biggest recent releases. We ship improvements every week, and the changelog lists every change, including API updates, new payment methods, and dashboard features.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h4><i class="fa-route" style="color:$primary;">:route:</i></h4></td><td><h4><strong>Smart routing v2</strong></h4></td><td>Per-network success-rate optimization. 1–3% lift in approval rate, no code changes.</td><td><a href="./#smart-routing-v2">#smart-routing-v2</a></td></tr><tr><td><h4><i class="fa-flask" style="color:$primary;">:flask:</i></h4></td><td><h4><strong>Payments API v3-beta</strong></h4></td><td>Renamed Payment object, capture_method enum, 30-day auth, multi-currency capture.</td><td><a href="./#payments-api-v3-beta-available">#payments-api-v3-beta-available</a></td></tr><tr><td><h4><i class="fa-face-smile" style="color:$primary;">:face-smile:</i></h4></td><td><h4><strong>Selfie liveness 2.0</strong></h4></td><td>Passive liveness — no head turns. Lifts completion rates by ~12%.</td><td><a href="./#selfie-liveness-2.0">#selfie-liveness-2.0</a></td></tr></tbody></table>

<a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/ErQsbFsgm6eg9BApdmPl/" class="button secondary" data-icon="clock-rotate-left">View complete changelog</a>
{% endcolumn %}
{% endcolumns %}

***

## Partner with Evolve

Agencies, consultancies, and software vendors can grow with Evolve through the partner program. Partners help businesses launch and scale on Evolve, and receive tools, training, and revenue opportunities in return.

The program has three tracks. Solution partners resell and bundle Evolve with their own services. Implementation partners build and maintain integrations for their clients. Technology partners build products that connect to Evolve. Every track includes a dedicated partner portal, certification courses, and a named contact on our partnerships team.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-type="image">Cover image (dark)</th><th data-hidden data-type="image">Cover image (dark)</th><th data-hidden data-card-cover-dark data-type="image">Cover image (dark)</th></tr></thead><tbody><tr><td><h4><i class="fa-handshake" style="color:$primary;">:handshake:</i> <strong>Become a partner</strong></h4></td><td>Solution, implementation, and technology partners earn revenue share, get co-marketing support, and a direct line to your partner success manager.</td><td><a href="https://gitbook.com/enterprise" class="button primary">Apply to the program</a> <a href="https://app.gitbook.com/o/2DnmWBpytIOUKeXExonU/s/R0VawBV5xcQ4exP2PlWS/" class="button secondary">Learn more</a></td><td><a href=".gitbook/assets/become-partner.png">become-partner.png</a></td><td><a href="/broken/files/3vW10FmnAdGqz6POjQ6e">Broken link</a></td><td><a href="/broken/files/QmLAQ0YDcM4IG0WcmMRA">Broken link</a></td><td><a href=".gitbook/assets/become-partner-dark.png">become-partner-dark.png</a></td></tr><tr><td><h4><i class="fa-key" style="color:$primary;">:key:</i> <strong>Already a partner?</strong></h4></td><td>Sign in to the partner portal for deal registration, marketing resources, training, and support.</td><td><a href="https://enterprise-demos.gitbook.io/evolve-docs?visitor.persona=partner&#x26;visitor.plan=enterprise" class="button primary">Sign in</a> <a href="https://enterprise-demos.gitbook.io/evolve-docs/partners?visitor.persona=partner&#x26;visitor.plan=enterprise" class="button secondary">Open the portal</a></td><td><a href=".gitbook/assets/already-partner.png">already-partner.png</a></td><td><a href="/broken/files/E9QPCdC59HhCmDFkc9GA">Broken link</a></td><td><a href="/broken/files/1UxnEY5n3pZcvxwMhMfh">Broken link</a></td><td><a href=".gitbook/assets/already-partner-dark.png">already-partner-dark.png</a></td></tr></tbody></table>

## Get help

Can't find what you need in the docs? Our support team, status page, and community are here to help, whether you're debugging an integration or responding to a production issue.

For the fastest answer, include your account ID, the request ID from the API response, and whether you're in test or live mode. Production incidents are prioritized, and you can follow the progress of any open ticket from your dashboard.

<table data-view="cards"><thead><tr><th></th><th></th><th></th></tr></thead><tbody><tr><td><h4><i class="fa-headset" style="color:$primary;">:headset:</i> <strong>Talk to support</strong></h4></td><td>For account-specific questions, integration help, or production incidents, open a ticket by starting a chat below.</td><td><button type="button" class="button primary" data-action="ask" data-icon="gitbook-assistant">How can we help?</button></td></tr><tr><td><h4><i class="fa-circle-check" style="color:$primary;">:circle-check:</i> <strong>Platform status</strong></h4></td><td>Real-time status of every Evolve service. Subscribe via email or RSS for incident updates.</td><td><a href="https://gitbook.com" class="button secondary">View status</a></td></tr><tr><td><h4><i class="fa-comments" style="color:$primary;">:comments:</i> <strong>Community</strong></h4></td><td>Real-time discussion with other Evolve customers and our team. Most product questions have a thread.</td><td><a href="https://gitbook.com" class="button secondary">Join the forum</a></td></tr></tbody></table>
