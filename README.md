# Is LazyBooks Safe? What's Verified About Plaid, Stripe and AI Access, What Isn't, and the Three Domains People Confuse (Plus a 60-Day Trial Checklist)

LazyBooks is a real product from LazyBooks LLC, on sale since 9 November 2026. Bank connections run through Plaid, card payments through Stripe, and hosting through AWS, so your bank password never reaches LazyBooks' own servers. What the company has not published is any security certification: no SOC 2, no ISO 27001, no uptime commitment, no status page. As of the last public check there were also no third-party reviews to read.

That combination answers "is LazyBooks safe" in three layers. Whether the company is real. Who actually holds your bank and card data. Whether you can walk away with your books if you don't like it. Below is what I could verify on each, including two details buried in the privacy policy and a permission model for AI assistants that is more specific than most established competitors publish.

> **Quick verdict**
>
> - **Price:** $19/month for up to 3 organizations, $5/month for each extra one, first 60 days free, launch rate locked for as long as you stay subscribed.
> - **Data handlers:** Plaid for bank feeds, Stripe for payments, AWS for hosting. LazyBooks says it never sees your bank password and stores no full card numbers.
> - **Certifications and reviews:** none published, and GetApp showed zero reviews when checked on 12 November 2026.
> - **Good fit:** a US owner running two or three small companies who needs clean books, reports and invoices, and who will spend the free trial checking the output.
> - **Bad fit:** anyone who needs payroll, 1099 filing, inventory, multi-currency, non-US tax support, a mobile app, or an accountant's multi-client view.
>
> 👉 [See the single published plan on LazyBooks' pricing page](https://lazybooks.com/pricing?fpr=li-40d41f)

## The one plan, in full

| Plan | What's included | Price | Billing cycle | Sign up |
| --- | --- | --- | --- | --- |
| LazyBooks (only published plan) | Up to 3 organizations, each with separate books and the full feature set: Plaid bank feeds with up to 2 years of history, reconciliation, P&L / balance sheet / cash flow, Stripe invoicing without a LazyBooks markup, QuickBooks Online import, team invites, MCP access for AI apps | **$19/month**; **+$5/month** per extra organization; **first 60 days free** | Monthly. No annual SKU is published on the pricing page | [Start the plan](https://lazybooks.com/pricing?fpr=li-40d41f) |

There is no free tier, no team plan and no enterprise tier. Every organization gets the same features, so the second and third businesses are not a stripped-down version.

One billing wrinkle is worth knowing before you enter a card. The pricing page advertises 60 days free, while the LazyBooks help center describes "a free trial of 30 days" and an annual option for additional organizations at $60 a year. Those two statements don't match, and no base-plan annual price appears on the pricing page. Ask support which applies to your account before you commit, and check the trial end date printed on Settings > Billing.

## Three different sites use the name LazyBooks

This is where most "is LazyBooks safe" searches go wrong, because the results mix three unrelated websites.

| Domain | What it actually is | Why it matters here |
| --- | --- | --- |
| **lazybooks.com** | The US double-entry bookkeeping product from LazyBooks LLC, launched 9 November 2026. Domain registered 5 March 2008 through NameCheap, registrant hidden behind a privacy service in Lewes, Delaware. Hosted on AWS | This is the product the price, Plaid and Stripe facts above describe |
| **lazybooks.co.uk** | A separate UK invoicing and receipt app. It states it is ICO registered and fully GDPR compliant, charges £1/$1 for the first month, and ships iPhone and Android apps with card, bank transfer and Klarna payments | Its ICO registration and GDPR claims belong to that company, not to LazyBooks LLC |
| **lazybooks.online** | Separately reviewed by Scamadviser, which concluded it is "legit and safe" on the strength of a valid SSL certificate | A certificate proves the connection is encrypted. It says nothing about who keeps your books |

The trap is real. If you search the brand name and land on the UK site, you'll read compliance language that has nothing to do with the US product, then sign up at lazybooks.com believing you verified something. Check the address bar before you read any trust claim.

## Where your bank and card data actually goes

LazyBooks' privacy policy lists its service providers by name, which makes this section checkable rather than a marketing promise.

**Bank connections** go through Plaid, the same aggregator used by a long list of US fintech products. LazyBooks states it never sees your bank password, which is how Plaid's model works: you authenticate inside Plaid's flow, and LazyBooks receives transactions. Up to two years of history can be pulled in.

**Payments** go through Stripe, both for your $19 subscription and for invoices your customers pay by card. No full card numbers are stored on LazyBooks' servers.

**Infrastructure** sits on AWS, with PlanetScale for the database, Dash0 for monitoring, Toggld for feature flags, Google for analytics and fonts, and Amazon SES plus Beehiiv for email. A third-party review summary describes hosting "on AWS with TLS and at-rest encryption," though LazyBooks has not published its own encryption specification.

**AI features** route through Amazon Bedrock, TypeSafe and OpenAI. Depending on the feature, a provider can receive transaction details, import data, questions you type, or the bookkeeping context needed to answer.

That's ten vendors with some slice of your data. It's a normal stack for software at this price. It also means "is LazyBooks secure" is partly a question about ten other companies, and the only one you can audit directly is Plaid, which has its own published security documentation.

## What LazyBooks can't show you

No SOC 2 report. No ISO 27001 certificate. No uptime commitment, no public status page, no user count, no funding announcement. The login page claims "bank-level encryption," which is a phrase rather than a standard anyone audits.

Third-party reviews were also absent. GetApp's LazyBooks listing showed zero reviews and no rating on 12 November 2026, and there was no Capterra or G2 review body. Anyone quoting a LazyBooks customer rating right now is inventing it.

Two editorial reviews exist. One, published 12 November 2026, scored it 3.5/5 and described it as "sold by a company that has not yet earned the benefit of the doubt," adding "we have not run a business on it." The other said plainly "we have not long-term tested it" and advised keeping QuickBooks, Xero or Wave running until banks and reports match.

None of that means the product is unsafe. A company that launched on 9 November cannot have finished a SOC 2 audit by December, and the absence of a status page is what you'd expect from a one-month-old startup. It does mean the reassurance has to come from your own trial rather than from a badge.

👉 [Check what the free trial covers before you decide](https://lazybooks.com/pricing?fpr=li-40d41f)

## Two privacy details most readers miss

The privacy policy was updated on 30 November 2026 and says the company does not sell personal information for money. Two clauses sit in it that affect what happens when you sign up.

**The affiliate cookie ignores your privacy choices.** If you open LazyBooks through an affiliate link, a cookie remembers that affiliate for up to 60 days "whatever you choose in Privacy choices." On signup, your user ID and email address are shared with FirstPromoter, the affiliate platform. This is standard affiliate plumbing and disclosed in writing, but it means the analytics opt-out in Settings does not cover referral tracking.

**Global Privacy Control switches off analytics only.** If your browser sends a GPC signal from a US state whose law recognises it, Google Analytics starts off. The help center adds that the same signal turns off the Meta Pixel. LazyBooks states it does not respond to Do Not Track signals at all.

A third detail belongs in a safety article: a sign-in lasts up to 400 days unless you sign out. On a shared or borrowed machine, that's a long session. The help center does document passkey sign-in, added from Login & Security within the first ten minutes of a session. There is no published mention of TOTP or SMS two-factor, so if a passkey isn't enough for you, ask support what else exists.

Deletion paths are also spelled out. CSV and QuickBooks export uploads are deleted within 3 days, books import files within 30 days, QuickBooks Online data within 30 days of the import finishing, and logs after about 30 days. Your books and attachments stay until you delete them or the organization owner deletes the organization. Removing a bank connection ends it at Plaid, but transactions already imported remain in your books.

## The AI permission model is the most reassuring thing on the site

LazyBooks runs an MCP server at `lazybooks.com/mcp`, which lets Claude, ChatGPT, Claude Code or Cursor read and, with permission, change your books. The published rules are unusually specific, and the specifics are what matter for safety.

Every connection needs your approval on a LazyBooks page, where you pick **View only** or **View and make changes**. You choose which organizations the app may touch and which is the default. An assistant cannot invite team members, change billing, connect banks, or change organization settings. Before its first change it must name the organization exactly. Every change is recorded in the transaction history with the connection that made it, so an AI edit leaves the same trail as a human one.

On the technical side: LazyBooks stores only hashes of the tokens it issues, each connection is capped at 120 requests a minute, and a connection stops working after 30 days without use. Settings > Connected Apps lists each app with its organizations, permissions and last use, and a Revoke button ends access immediately. If the app runs on your own computer, such as Claude Code or Cursor, the approval page warns you and tells you to continue only if you started the connection.

If you plan to try the AI side, start with View only for the first week. You get the read benefits, and nothing can be miscategorised while you learn how the suggestions behave.

## How to read Scamadviser's score of zero

Scamadviser's page on lazybooks.com contradicts itself. The top of the page shows a Trust Score of 0, and the summary text on the same page reads "lazybooks.com is very likely not a scam but legit and reliable."

The negative factors listed are the registrant hiding their identity through a privacy service, a low Tranco traffic rank, a registrar the site says attracts a high percentage of spam and fraud domains, and an SSL check flagging an issue. The positive factor is the domain's age, roughly 18 years. The page also carries affiliate links for VPN and identity-protection products.

Treat it as an automated heuristic that scored a one-month-old site with hidden WHOIS data, not as a judgment. The SSL flag in particular conflicts with the fact that the site loads normally over HTTPS and that another Scamadviser listing treats a valid certificate as proof of safety. On domain age, the number to remember is the product's: LazyBooks opened to everyone on 9 November 2026, so the software is about a month old even though the domain dates to 2008.

## What it does, and what will make you leave

It does bank and card sync through Plaid, one AI category suggestion per transaction that you approve with a click, rules for repeat merchants, monthly reconciliation, Stripe payout matching, and P&L, balance sheet and cash flow reports that update as you approve, filterable by project. Reports carry a cash and accrual switch, which is newer than the November review that described cash-basis only. Invoices support recurring billing, and US businesses get automatic sales tax rates in Settings. QuickBooks Online import, CSV customer import, team invites and in-app questions round it out.

It does not do payroll, 1099 filing, inventory, multi-currency, mileage or time tracking, and there is no accountant login, no practice dashboard and no per-client pricing. There is no iOS or Android app. The product is built around US small business, with no UK or EU VAT, no Making Tax Digital and no other non-US tax support. Currency should be treated as USD only.

Country availability isn't published either. Bank linking depends on Plaid, so confirm your bank connects from your country during signup rather than assuming UK, Australian or Canadian support.

For context on cost, QuickBooks Simple Start lists at $38/month and Intuit's own documentation says each company needs its own subscription, so three companies run $114/month, or $1,368 a year, against $228 a year here. Wave Pro is $19/month per business. Xero's US plans start around $27/month for Early. All three do things LazyBooks doesn't, mainly payroll and multi-currency, which is why the price gap exists.

## A 60-day trial that actually tests the safety question

1. Keep your current bookkeeping running. Export from QuickBooks, Xero or Wave first, and don't cancel anything until the numbers agree.
2. Create one organization and connect one bank through Plaid. Read the Plaid approval screen as it appears and confirm your institution and country are supported.
3. Run a month you've already closed. Compare the P&L in both systems, cash and accrual, and reconcile the balance sheet.
4. Approve categories slowly for the first two weeks. One suggestion per transaction is the design, and the rules only get useful after you've corrected a few.
5. Give any AI app View only at first. Revoke it from Settings > Connected Apps when you're done testing.
6. Try the exits. Export your data, delete a test organization, and note that deleting an organization does not cancel your subscription.
7. Confirm the billing terms in writing: whether your trial is 60 days or 30, the $60/year option for extra organizations, and the refund policy, which isn't published anywhere I could find.

👉 [Run one real month on the free trial before you pay anything](https://lazybooks.com?fpr=li-40d41f)

## The decision rule

Two or three US companies, clean books, reports and invoices, no payroll: this is the cheapest legitimate option of its kind, and 60 days is enough time to prove the reports match your old system.

One company only: the multi-business math doesn't apply to you, and Wave's free Starter or $19/month Pro per business is the more direct comparison.

Payroll, 1099s, inventory, multi-currency, non-US tax, or a bookkeeper managing ten clients: none of those exist here yet, and the missing accountant view alone rules it out for practice work.

You need a certified security program or an uptime SLA before you can put client data in: nothing is published, so wait.

Two things to settle before entering a card. Ask support for the refund and cancellation terms in writing, since they aren't on the site. And check that Plaid connects your bank from your country during signup rather than after you've migrated a year of transactions.

👉 [Start with the plan and trial details at LazyBooks](https://lazybooks.com/pricing?fpr=li-40d41f)
