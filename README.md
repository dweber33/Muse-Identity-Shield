# Identity Shield
 
**Do-it-yourself identity theft protection, built as a space in Meta's Muse app.**
 
Identity Shield is a prompt that has Muse build you a personal identity protection hub: credit freezes you can lift and re-freeze from one screen, a full consumer report from every agency that keeps a file on you, monitoring and alerts, data broker cleanup, and a step-by-step recovery plan if something goes wrong. It covers what paid services like LifeLock or Aura offer, using free official tools wherever possible.
 
> [!IMPORTANT]
> Identity Shield is an independent project. It isn't affiliated with or endorsed by Meta, the credit bureaus, or any agency or company named here, and it isn't legal or financial advice. Agency names, links, and rules change, so the prompt tells Muse to verify everything against official sources. Last reviewed November 2026.
 
## Why this exists
 
Paid identity protection services charge a monthly fee, but most of what they do rests on protections you can get for free:
 
- Security freezes at Equifax, Experian, and TransUnion are free by federal law, and a bureau must lift yours within an hour when you ask online or by phone.
- You can pull your credit reports from all three bureaus every week at AnnualCreditReport.com.
- The federal government runs its own protections, including E-Verify Self Lock, the IRS Identity Protection PIN, and IdentityTheft.gov.
What's usually missing is one place that ties it all together, tracks what you've done, and tells you what to do next. That's what this space is for.
 
## What's inside
 
| Tab | What it does |
|---|---|
| **Dashboard** | A protection coverage meter, freeze status at a glance (green, yellow, red), new alerts, and what's due next |
| **Freeze & Lock Center** | One card per agency with status, official links, and Freeze, Temporary Lift, and Check Status buttons, plus a Thaw Planner that lifts only the agencies a lender will check, for the shortest possible window |
| **My Full Consumer Report** | Every report you're entitled to, with dates, plus one combined summary that flags accounts, inquiries, or addresses you might not recognize |
| **Monitoring & Alerts** | Free bureau monitoring, breach alerts, and, if you connect your email, background watching for signs of fraud |
| **Data Broker Cleanup** | Opt-out links for people-search sites, request tracking, and re-check reminders |
| **Household** | Credit freezes for kids, and steps for an older parent or a family member who has died |
| **If Something Happens** | A one-button recovery playbook, an incident log, and dispute letter templates |
 
The space also keeps you on a routine: a monthly check-in, quarterly specialty reports and data broker re-checks, and yearly renewals.
 
## Compared with a paid service
 
| Paid service feature | Identity Shield equivalent |
|---|---|
| Credit lock | Security freezes at the big three bureaus and the specialty agencies |
| Three-bureau credit monitoring | Free monitoring that together covers all three bureaus, plus free weekly reports |
| Credit report | A full consumer report covering the big three, the specialty agencies, and your Social Security, IRS, and E-Verify records |
| Dark web monitoring | Breach alerts for your email addresses and phone number |
| SSN monitoring | E-Verify Self Lock, an IRS Identity Protection PIN, a claimed my Social Security account, and IRS wage and income transcript checks |
| Change-of-address alerts | USPS Informed Delivery, plus email watching for change-of-address confirmations |
| Bank and card monitoring | Transaction alerts at each of your banks and card issuers |
| Phone takeover protection | Your carrier's number lock, SIM-swap protection, and port-out PIN |
| Home title monitoring | Your county recorder's property fraud alert, where one is offered |
| Data broker removal | Tracked do-it-yourself opt-outs, with paid removal listed as optional |
| Identity restoration | A recovery playbook, an incident log, and dispute letter templates |
| Identity theft insurance | A check for coverage you may already have through home or renters insurance, your employer, or your cards |
 
**What it can't replace:** a human case manager who makes calls for you, and insurance that pays you back for losses.
 
## Before you start
 
- **A Muse account.** Spaces are available wherever Muse is.
- **A password manager.** Your freeze PINs and agency logins go there, never into Muse.
- **Time for the first round of freezes.** You'll verify your identity at each agency yourself, and some agencies mail you a PIN. After that, lifting and re-freezing is quick.
## Quick start
 
1. Open Muse and paste [the prompt](#the-prompt). If your account offers Confidential VM, turn it on first.
2. Answer the setup questions about your state, household, carrier, banks, and upcoming plans. Muse won't ask for your Social Security number.
3. Work through everything marked red. Muse opens each official page, and you sign in and confirm.
4. Save each PIN and login in your password manager as you go.
5. Pin the space to your sidebar or main tabs.
6. Optional: connect your email to Muse with read-only access so the space can watch for fraud alerts.
## The prompt
 
Copy everything in this block into Muse.
 
```text
Build me a space called "Identity Shield": my personal identity theft protection command center. It should cover everything a paid service like LifeLock or Aura offers (credit freezes, monitoring and alerts, a full consumer report, data broker removal, and recovery help), using free official tools wherever possible. I'm in the US.
 
GROUND RULES (for everything in this space)
- Never ask for, store, or display my Social Security number (not even the last 4), date of birth, passwords, security answers, freeze PINs, or full account numbers (last 4 is fine). For PINs and logins, only note where they're saved (e.g., "password manager").
- Never place, lift, or remove a freeze or lock, or change any security setting, without my explicit yes at that moment. Show me exactly what you're about to do first.
- When a step needs me to sign in or enter sensitive info, open the official page (or give me the link) and let me take it from there.
- Use only official sites. Verify every link and phone number against the agency's own website or the CFPB's current list of consumer reporting companies before adding it, and flag anything you couldn't verify. Never reach these sites through links in emails or texts.
- Use free security freezes, not paid "credit lock" products.
- Keep a log of every action you take in this space (what, when, result).
- Plain language, with a one-line "why this matters" on every item.
 
BEFORE YOU BUILD, ASK ME:
My state; whether I have kids or help manage an older parent's affairs; my mobile carrier; my banks and card issuers (names only); whether I own a home (and which county); whether I'll be applying for credit, an apartment, or a job soon; whether I've had identity theft or breach notices before; and which apps I've connected to you.
 
TABS
 
1. DASHBOARD
- Protection coverage meter: how many of the protections below are in place vs. missing.
- Freeze status at a glance: green = frozen, yellow = temporarily lifted (with countdown), red = not frozen or needs action.
- New alerts, overdue tasks, and what's due next.
 
2. FREEZE & LOCK CENTER
One card per item with status, date placed, where the PIN is saved, official link, phone number, and buttons for Freeze, Temporary Lift (with an end date), and Check Status.
- Credit bureaus (each needs its own freeze): Equifax, Experian, TransUnion.
- Specialty agencies: Innovis, NCTUE (phone and utility accounts), ChexSystems (bank accounts), LexisNexis Risk Solutions (also covers SageStream), The Work Number (employment and income), Clarity Services, MicroBilt, CoreLogic Teletrack, TeleCheck, plus any others the current CFPB list says accept freezes.
- Other locks and opt-outs:
  - E-Verify Self Lock in myE-Verify (expires after 1 year; remind me 30 days before)
  - IRS Identity Protection PIN (new each year; remind me in January before tax season)
  - my Social Security account (create it so no one else can, or block electronic access)
  - USPS Informed Delivery (claim it so no one else can)
  - Mobile carrier number lock / SIM-swap protection / port-out PIN
  - Prescreened offer opt-out at OptOutPrescreen.com (track when it expires)
- Thaw Planner: when I say "I'm applying for a [car loan / credit card / apartment / phone plan / bank account / job]," tell me which agencies are likely to be checked, remind me to ask the company which one they'll use, and lift only those for the shortest window with an automatic end date. Warn me which ones take longer so I can plan ahead. Afterward, confirm with me that everything is frozen again.
 
3. MY FULL CONSUMER REPORT
- A checklist of every report I'm entitled to, with last-pulled date, next-due date, and how to request each:
  - Equifax, Experian, TransUnion (free weekly at AnnualCreditReport.com; suggest a rotation)
  - Specialty reports: Innovis, NCTUE, ChexSystems, Early Warning Services, LexisNexis full file disclosure, The Work Number, MIB (medical/insurance), insurance claims history, and tenant screening
  - Government records: Social Security earnings record (earnings I don't recognize = red flag), IRS wage and income transcript (W-2s or 1099s I don't recognize = red flag), and myE-Verify case history
- When I upload a report, pull out only: accounts (creditor, type, date opened, status, last 4), hard inquiries, addresses, names and aliases, employers, collections, and public records. Combine everything into one summary across all reports, flag anything I might not recognize or that doesn't match between reports, and give me dispute steps and links. Then remind me to delete the original upload.
 
4. MONITORING & ALERTS
- Recommend free monitoring that, combined, covers all three bureaus, plus breach alerts for my email addresses and phone number (e.g., Have I Been Pwned). Track what I've signed up for here.
- If I've connected my email, watch it in the background for credit or fraud alerts, account sign-ups I didn't make, password resets or login codes I didn't request, change-of-address confirmations, breach notices, and IRS or SSA notices. Put them on the dashboard ranked by urgency, with what to do next.
- Checklist: transaction alerts on every bank and card account; authenticator-app or passkey 2FA on my email, bank, carrier, and credit bureau accounts; a security checkup on my main email and social accounts; and a property fraud alert with my county recorder if I own a home and my county offers one.
- Check whether my homeowners or renters insurance, employer benefits, or credit cards already include identity theft insurance or restoration services.
 
5. DATA BROKER CLEANUP
- List the major people-search and data broker sites with their opt-out links. Track each request (submitted / confirmed / re-listed) and remind me to re-check every 3 months. Include any data broker deletion tool or privacy rights my state offers. If a paid removal service would save real effort, list it as optional with the cost and trade-offs.
 
6. HOUSEHOLD (only if it applies)
- Credit freezes for my kids (parents can freeze for children under 16) and steps for protecting an older parent or a family member who has died.
 
7. IF SOMETHING HAPPENS
- A big "I think my identity was stolen" button that walks me through: reporting at IdentityTheft.gov, calling the company where the fraud happened, placing a fraud alert (initial lasts 1 year; extended lasts 7 years with an FTC Identity Theft Report), freezing anything not yet frozen, changing passwords, IRS Form 14039 if it's tax-related, a police report if needed, and disputing every fraudulent item.
- An incident log (date, who I spoke with, reference numbers, next step) and ready-to-use dispute letter templates.
 
ROUTINE
Show this space on my main tab on the 1st of every month, and surface it whenever there's a new alert. Monthly: review alerts and pull one bureau report. Quarterly: specialty reports and the data broker re-check. Yearly: Self Lock renewal, IRS IP PIN, and a full review.
 
DESIGN
Calm, clean, and mobile-friendly. Big, obvious Freeze and Lift buttons. I should understand my status in under 10 seconds.
 
Build the Dashboard, Freeze & Lock Center, and If Something Happens tabs first, then add the rest. If anything here isn't possible in a space, tell me and suggest the closest alternative.
```
 
## Things to ask once it's built
 
- "Walk me through freezing everything that's still red."
- "I'm applying for a car loan next week. Plan my thaw."
- "Here's my TransUnion report. Summarize it and flag anything I might not recognize."
- "I got an email about an account I didn't open. What do I do?"
- "Run my quarterly check."
## Privacy and safety design
 
A hub that held your Social Security number and freeze PINs would be the most valuable thing a thief could break into. So the prompt sets hard rules:
 
- **No secrets stored.** Muse never asks for, stores, or displays your Social Security number, date of birth, passwords, security answers, freeze PINs, or full account numbers. It only notes where a PIN is saved.
- **You approve every change.** Muse can't place, lift, or remove a freeze or lock without your explicit yes in the moment.
- **You handle sign-ins.** Muse opens the official page, and you enter the sensitive details.
- **Official sites only.** Links and phone numbers are checked against each agency's own site or the CFPB's list, and Muse never follows links from emails or texts.
- **Reports are minimized.** From an uploaded report, Muse keeps only what it needs to spot problems, then reminds you to delete the original.
- **Everything is logged.** Every action Muse takes in the space is recorded.
Muse can store logins and act on websites, so you could let it flip freezes on its own. This project deliberately doesn't. A freeze only protects you if lifting it takes something only you have.
 
Two Muse settings worth checking:
 
- **Confidential VM**, if your account has it. It encrypts your Muse data with a key only you hold.
- **Email access.** Read-only is all this space needs.
> [!WARNING]
> Never commit personal information to this repository or paste it into an issue. That includes credit reports, screenshots of your space, PINs, and account numbers.
 
## What it covers
 
| Agency | What its file covers |
|---|---|
| Equifax, Experian, TransUnion | Credit history used for most loans and cards |
| Innovis | Credit history used by some lenders |
| NCTUE | Phone, utility, and pay-TV accounts |
| ChexSystems, Early Warning Services | Checking and savings account history |
| LexisNexis Risk Solutions | Identity, insurance claims, and other records (its freeze also covers SageStream) |
| The Work Number | Employment and income |
| Clarity Services, MicroBilt, CoreLogic Teletrack | Alternative and subprime lending |
| TeleCheck | Check writing |
| MIB | Medical information from life and health insurance applications |
 
Other protections tracked in the space: E-Verify Self Lock, the IRS Identity Protection PIN, my Social Security, USPS Informed Delivery, your carrier's number lock, and OptOutPrescreen.com.
 
The prompt has Muse confirm which agencies currently accept freezes and look up current contact details. For the full list, see the CFPB's [list of consumer reporting companies](https://www.consumerfinance.gov/consumer-tools/credit-reports-and-scores/consumer-reporting-companies/companies-list/).
 
## Official resources
 
- [AnnualCreditReport.com](https://www.annualcreditreport.com): free weekly credit reports from all three bureaus
- [Equifax](https://www.equifax.com/personal/credit-report-services/), [Experian](https://www.experian.com/help/), and [TransUnion](https://www.transunion.com/credit-help): freezes and fraud alerts
- [FTC: Credit freezes and fraud alerts](https://consumer.ftc.gov/articles/what-know-about-credit-freezes-and-fraud-alerts)
- [IdentityTheft.gov](https://www.identitytheft.gov): report identity theft and get a recovery plan
- [myE-Verify](https://www.e-verify.gov/mye-verify): Self Lock for your Social Security number
- [IRS Identity Protection PIN](https://www.irs.gov/ippin)
- [my Social Security](https://www.ssa.gov/myaccount/)
- [USPS Informed Delivery](https://informeddelivery.usps.com)
- [OptOutPrescreen.com](https://www.optoutprescreen.com): opt out of prescreened credit offers
- [Have I Been Pwned](https://haveibeenpwned.com): data breach alerts
## Limitations
 
- **US only.** Every agency and law it relies on is American.
- **Muse can't skip identity checks.** You'll verify yourself at each agency, and some PINs arrive by mail.
- **Alerts only see what you connect.** Without email connected, the space relies on reminders and the alerts you sign up for elsewhere.
- **Some tools are seasonal.** The IRS IP PIN tool is generally available from mid-January through mid-November, which is why the space reminds you in January.
- **Spaces are new.** Muse added spaces in November 2026, and features may change. If part of the prompt isn't supported, Muse is told to say so and suggest the closest alternative.
## Contributing
 
Agency names, links, and rules change. If something here is outdated, open an issue or a pull request with a link to the official source. Prompt improvements are welcome too, especially ones you've tested in Muse.
 
Keep personal information out of everything you submit.
 
## License
 
MIT. See [LICENSE](LICENSE).
 
