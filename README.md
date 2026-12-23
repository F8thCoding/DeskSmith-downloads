<img src="images/icon.png" width="72" height="72" alt="">

# DeskSmith

[![Latest version](https://img.shields.io/github/v/release/F8thCoding/DeskSmith-downloads?label=latest%20version&color=1d3f8f)](https://github.com/F8thCoding/DeskSmith-downloads/releases/latest)

**Your business email, answered before you open it.**

For people who run a small business and answer their own email: customers asking for quotes, suppliers sending
invoices, shipments to follow, promises to keep. DeskSmith is a Windows app whose AI agents draft your replies, check
your invoices and follow your shipments, on your own Claude subscription. You read the work and click send: nothing is
sent or saved until you say so.

**Free for 7 days, with every feature and no card. Then €7.99 a month, or €79.90 a year (two months free)**, plus your Claude Pro or Max subscription.

**[Download DeskSmith for Windows](https://github.com/F8thCoding/DeskSmith-downloads/releases/latest/download/DeskSmith-Setup.exe)**
· Windows 10 or 11 · works with Gmail, Outlook, Microsoft 365, Thunderbird or another email account

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/demo-dark.gif">
  <img src="images/demo-light.gif" alt="DeskSmith at work: a customer's email asking for a quote comes in, the agent writes a reply, and you read it and save it to your Drafts">
</picture></p>

### "I spend half my day answering email."

Every email that needs an answer gets a draft, written from the email, your earlier emails with that person and the
folders you share. DeskSmith can learn your writing style from your sent mail, and it learns from the changes you make.
Email in a language you don't read gets its reply in that language, with yours beside it, sentence by sentence.
Newsletters and junk go to Others and Spam, out of your way.

### "I forget what I promised, and I forget to chase payment."

Dates promised in your emails, yours and theirs, are listed in one place: DeskSmith reminds you the day before yours
are due and drafts a friendly follow-up when theirs pass. A yes to your quote gets its invoice drafted from the quoted
prices, and the job is followed until it's paid and delivered. The finance agent keeps track of what's paid and what's
overdue, and follows up what's unpaid.

### "I nearly paid a fake invoice."

The finance agent checks the arithmetic, the VAT and the bank details of the invoices you receive, and warns you when a
supplier's bank account isn't the one they used before. Your own drafts are checked before they go out too: a weekday
that doesn't match its date, a price unlike your earlier quote, a delivery promised before the goods arrive.

### And more

- **Shipments.** The logistics agent tracks shipments, compares carriers and prepares shipping paperwork.
- **Research.** The research agent searches the web and writes a report that links every source.
- **Runs on your computer.** DeskSmith has no server of its own, and it sends its developer nothing about how you use
  it. Its license check tells Polar, which sells it, your license key and nothing else about you: see
  [what goes where](#privacy).

If DeskSmith saves you time, click ⭐ **Star** at the top of this page: it helps other people find it.

## Download

**[Download DeskSmith for Windows](https://github.com/F8thCoding/DeskSmith-downloads/releases/latest/download/DeskSmith-Setup.exe)**
(Windows 10 or 11, 64-bit)

You also need:

- **A Claude Pro or Max subscription.** DeskSmith's agents run through Claude Code on your subscription, within its
  usage limits, so nothing is billed by usage.
- **Or an Anthropic API key**, if you'd rather pay as you go: in **Settings > Claude**, click **Sign in with an API account**. Every
  task is then billed to that account at API prices, including the work DeskSmith does by itself, such as reading bills
  and shipping mail. Set a spending limit in the Anthropic Console. DeskSmith uses an API key only if you choose to.
  The account needs credit: after you sign in, DeskSmith checks it with one tiny request (well under a tenth of a
  cent), and tasks wait until Claude answers on it.
- **Your email**, for the email agent: Mozilla Thunderbird, with the connector DeskSmith gives you, or a Gmail,
  Outlook.com, Microsoft 365 or other IMAP account that DeskSmith connects to directly.

## Free for 7 days, then a license

DeskSmith is free for 7 days from the day you first open it, with every agent and every feature, and without a card
or an account. After that the agents need a license: €7.99 a month, or €79.90 a year (any VAT is included; in the US,
Canada and India, tax is added at checkout). Until you add one, new email and your requests wait in the queue,
DeskSmith's own daily work (payment reminders, the morning shipment check) pauses, and everything DeskSmith already did
stays where it is.
Each time DeskSmith starts without a license, a window says how many days of the trial are left, or that it has ended,
and the bar at the top counts down the trial's last 3 days. If your trial started before version
1.2.1, it has up to 7 days left from the day you update.

- **Buying.** Click **Buy DeskSmith** in the app (in that window, in **Settings > DeskSmith**, and in the bar at the
  top in the trial's last 3 days), or [buy it here](https://buy.polar.sh/polar_cl_5DoH7LgnTPFUlK6zNtiK25txLKNhWIDs7Y54o11OY0Q). Polar,
  which sells DeskSmith as its merchant of record, takes the payment, handles the VAT or sales tax that applies where
  you live and keeps your invoices. Your card details go to Polar, never to DeskSmith.
- **Your license key** is on the page Polar shows when you've paid, and in Polar's
  [customer portal](https://polar.sh/desksmith/portal) (**Find your license key** in **Settings > DeskSmith** opens
  it): sign in there with the email you bought with, and Polar emails you a code. Then paste the key in
  **Settings > DeskSmith** and click **Activate**.
- **Two computers.** A license works on two computers at a time. To move it, click **Deactivate on this computer** in
  **Settings > DeskSmith** on the old one first, or remove the old computer in the customer portal.
- **Cancelling.** Cancel in the customer portal (**Manage your license** in **Settings > DeskSmith** opens it): DeskSmith
  keeps working until the end of the period you paid for, and you can undo the cancellation until then.
- **When Polar can't be reached.** DeskSmith checks your license with Polar once a day. If it can't reach Polar, your
  license keeps working for 7 days; then the agents wait until DeskSmith can check it again.

## Install

1. Run **DeskSmith-Setup.exe**. It installs for you only, without administrator rights.
2. Windows may say *Windows protected your PC*: the installer isn't signed with a code-signing certificate yet.
   Click **More info**, then **Run anyway**.
3. DeskSmith opens. If Claude Code isn't on this computer, click **Install Claude Code**. Then click **Sign in with
   Claude** and sign in, in your browser, with the account that has your subscription.
4. Connect your email: Thunderbird the way the dashboard shows you, or Gmail, Outlook or another account in
   **Settings > Email**.

Closing the window keeps DeskSmith working in the background: click its icon next to the clock to open it again, or
right-click the icon to quit. Settings can start it when you sign in to Windows.

## Updates

DeskSmith looks for a new version every few minutes.

- **Important updates install themselves** as soon as they're out. The agents finish what they're doing first, and if the
  window is open you get a minute's notice. DeskSmith starts again within seconds, a notification says what's new, and
  what you were writing is still there.
- **Small updates are up to you.** A **1** at Settings says there is one: **Settings > DeskSmith** says what's new, and
  **Update now** installs it.

Your work and settings stay as they are, and DeskSmith only installs updates signed with its own key.

## Where things are

- The app: `%LOCALAPPDATA%\DeskSmith`
- Your work, settings, the Thunderbird connector and your email sign-in: `%APPDATA%\DeskSmith`. Uninstalling
  DeskSmith (Windows Settings > Apps) leaves this folder alone; delete it yourself if you want everything gone.
- The day your free trial started is kept in that folder and in two places outside it: the Windows registry, and a
  file shared by every Windows account on this computer. So installing DeskSmith again, or using it from another
  account, doesn't start a new trial. Nothing else is kept there.

## Privacy

DeskSmith runs on your computer. It has no server of its own, and it sends its developer nothing about how you use
it. What leaves your computer goes to:

- **Anthropic, through Claude Code:** what the agents work on. That's the emails DeskSmith passes them, their
  attachments, the folders you share with them and what you type. When you click **Learn my writing style**, it's
  also your last 30 sent emails, in your own words only (no quoted emails, no email addresses). And when a reply goes
  out changed, DeskSmith sends the agent's draft and what you sent, to learn from your edits. It goes under your own Claude account or API key, and
  Anthropic's privacy policy and your account's privacy settings decide how it's kept and used. Claude Code may also
  send Anthropic its own usage and error reports, as it does when you use it yourself.
- **Websites:** the agents search the web and open pages, such as a supplier's invoice link or a carrier's tracking
  page. Those sites see your internet address, as when you browse. An agent opens only addresses that came from
  outside DeskSmith, exactly as written there: in an email, a file, your own words or a search result. It can't make up
  an address, so it can't slip your information into one.
- **Google, Microsoft or your mail provider**, if you connect Gmail, Outlook or another account instead of using
  Thunderbird: DeskSmith connects from your computer straight to them, encrypted, to read your Inbox and Junk folders
  and send the replies you approve. It also looks in your sent mail for the replies you send yourself (which email
  each one answers, and who it went to), so it drafts no reply to an email you've already answered. If you turn on
  drafts in your mailbox, it also puts drafts in your Drafts folder. Nothing passes through anyone else.
- **Polar, which sells DeskSmith:** when you activate a license, and once a day after that, DeskSmith sends Polar your
  license key, a number that stands for this computer (made from Windows' own ID for it, which can't be worked out
  from the number) and a name for the activation, such as *Windows computer, activated 2027-01-14*, so you can tell
  your computers apart in the customer portal. Polar answers whether the license holds, with the email it was bought
  with, which **Settings > DeskSmith** shows. You pay on Polar's page in your browser, so DeskSmith never sees your
  card. Polar's [privacy policy](https://polar.sh/legal/privacy) covers what it keeps.
- **Anthropic or Polar, for the date:** about once an hour DeskSmith asks `api.anthropic.com` for the time (or
  `api.polar.sh`, when Anthropic doesn't answer), so turning the computer's clock back can't stretch the free trial.
  The request carries nothing about you; like any website, they see your internet address.
- **GitHub:** DeskSmith asks it whether there's a new version, and downloads it from there.
- **The people you write to:** only the replies you approve, sent by Thunderbird or from your email account.

Everything else stays in `%APPDATA%\DeskSmith`: copies of the emails DeskSmith read, the agents' work and your
settings. It's stored like your other files, so anyone who can sign in to your Windows account can read it. Your
email password or sign-in is encrypted for your Windows account, so a copy of the file alone is no use to anyone,
but programs running as you can still read it. **Disconnect** in **Settings > Email** deletes it. Your license key is
encrypted the same way.

## Accuracy

The agents are AI, and AI makes mistakes. An agent can misread an email, get a name, amount or date wrong, or say a
page supports something it doesn't. That's why nothing goes out until you approve it. Read every draft, check amounts
and due dates against the original, and open the sources a research report cites. A tracking status is only as
current as the carrier's page. Nothing DeskSmith produces is legal, tax, financial or other professional advice.

Each piece of work shows the email it came from, and anything the agent thinks you should check before relying on it:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/finance-dark.png">
  <img src="images/finance-light.png" alt="The finance agent's check of a supplier's invoice: the email it came from, and a warning that the bank account isn't the one the supplier used before">
</picture>

## License

© 2026 [Neagenia S.R.L.](https://neagenia-limited.eu) All rights reserved.

DeskSmith is commercial software. You may install it and use it free for 7 days. After that, using its agents takes
a license, sold by Polar as DeskSmith's merchant of record under its [buyer terms](https://polar.sh/legal/checkout-buyer-terms).
A license may be active on two computers at a time, for as long as its subscription runs.

You may not copy, sell, rent, lend or redistribute DeskSmith or a license key, modify or reverse engineer DeskSmith, or
get around its license check or free trial, in whole or in part, except as the law expressly allows. To show DeskSmith
to someone, share the link to this page rather than the installer.

DeskSmith is provided as is, without warranty of any kind. To the extent the law allows, neither Neagenia S.R.L. nor
DeskSmith's author is liable for any loss or damage from using it, including from an email sent, a payment made or a
decision taken on the agents' work. Nothing here limits the rights you have as a consumer where you live.

DeskSmith is an independent app, not made or endorsed by Anthropic. Claude and Claude Code are Anthropic's, and your
subscription or API account is under Anthropic's terms. DeskSmith includes open-source software, which keeps its own
license.

## Problems and ideas

Report a problem or suggest an idea on the [Issues page](https://github.com/F8thCoding/DeskSmith-downloads/issues).
You need a free GitHub account. Please include:

- your DeskSmith version (in **Settings > DeskSmith**) and your Windows version
- what you did, what happened, and what you expected instead
- the lines from **Activity** around the problem. If DeskSmith stopped or misbehaved, add the end of
  `%APPDATA%\DeskSmith\desksmith.log`. Read it first: it can name your files and folders.

Issues are public. Don't paste your emails, attachments, names, addresses, account numbers or keys: describe them, or
replace them with made-up ones.

For a security problem, don't open an issue. Use **Report a vulnerability** on the
[Security tab](https://github.com/F8thCoding/DeskSmith-downloads/security), so the details stay private until it's
fixed.

## What's new

See [Releases](https://github.com/F8thCoding/DeskSmith-downloads/releases).
