# Reddit Ads Agent

Six skills that look at your Reddit Ads and help you decide what to do next. Your AI assistant audits the account, finds communities and keywords, writes ads without an advertising tone, sorts the comments, compares placements and plans one clean test. You see the dates and the numbers behind each answer, and what could not be checked.

"Agent" means that the assistant carries one Reddit Ads task from your question to a list or a draft that you decide on: it does not run by itself, does not watch your account and changes nothing without your yes.

Reddit did not build this plugin and does not sponsor or endorse it.

## How to start

1. Install the plugin.
2. Pick the way that fits your question:
   - **Without any account data:** for the audience, the ads and the test plan, a description of your product and your customer is enough.
   - **With files:** export reports from Reddit Ads as CSV and add them to the chat, or paste the comments. This works without a connector.
   - **With live data:** for the audit, the placements and the comments, open the settings of your AI app and add an MCP connector that can read Reddit Ads.
3. Ask a question from the list below. The skill tells you if it needs anything else.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Do a full audit of my Reddit campaigns and give me a fix list."
- "Find subreddits and keywords for our coffee grinder, and tell me what to exclude."
- "Draft five honest Reddit ads for our free trial."
- "Which comments under my ads need an answer? Write the replies."
- "Are conversation ads worth it for us, or should we stay in the feed?"
- "I want to test two Reddit ads. How many days and how much money?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `reddit-ads-full-audit` | "Audit my Reddit campaigns" | A fix list in order, with the spend each problem affects |
| `reddit-ads-placement-comparison` | "Mobile or desktop, feed or conversations?" | One answer for each row: separate, keep, test, exclude or too little data |
| `reddit-ads-audience-finder` | "Where are my buyers on Reddit?" | Communities, interests and keywords, with a reason to target, test or exclude each |
| `reddit-ads-copy-drafts` | "Draft ads for Reddit" | Four to six ads, with counted characters and a source for every claim |
| `reddit-ads-comment-replies` | "Sort my Reddit ad comments" | Comments by type, drafts of replies, and what to change on the page or in the ad |
| `reddit-ads-ab-test` | "Set up a split test" | What differs, the budget, the days and a decision rule written before the start |

## What data each skill uses

| Skill | Data |
|---|---|
| `reddit-ads-full-audit`, `reddit-ads-placement-comparison` | Settings and reports from Reddit Ads |
| `reddit-ads-comment-replies` | The comments under your ads. User names are not needed |
| `reddit-ads-audience-finder`, `reddit-ads-copy-drafts` | What you say about the product, the offer and the customer |
| `reddit-ads-ab-test` | Your question and your limits, and past spend and results if you have them |

## Stay in control

The plugin is made of text instructions, with no automation, script or connector inside. The connector you add decides what the assistant can read or change.

`reddit-ads-full-audit` and `reddit-ads-ab-test` never change anything. With a connector that allows it, the other four can:

- edit targeting, placements, hours, budgets or ad text;
- create ads or ad groups, always paused;
- post a reply;
- lock or remove a comment, or mark it as spam.

Before that, you see the exact text, or the old and the new value, and the assistant waits for your yes. Every public reply needs a separate yes. Starting an ad needs one too, because it costs money. These are instructions and not a technical lock, so look at the permissions of your connector as well.

The plugin does not:

- make video or pictures;
- write comments, reviews or posts that look like they come from ordinary users;
- influence how Reddit approves, prices or shows ads;
- predict the number of results or their cost.

## If something does not work

- **No data:** see if the connector is signed in and has access to the right ad account. You can also add an export.
- **Fewer rows than expected:** a breakdown in the Reddit dashboard has 100 rows at most. Choose fewer campaigns or export a report.
- **Nothing by hour or device:** some reports do not contain these numbers. The placement skill explains what to do then.
- **A community does not open for the assistant:** the skill gives you a reading list. Paste your notes and leave out user names.
- **A reply is not posted:** the connector may only read, or your user may not be an administrator. Copy the reply and post it from the advertiser's account.
- **"Too little data":** a few results are not enough for a verdict. Wait, or choose a longer period.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Use the Issues tab of this repository for questions and problems, and leave out personal data and account data.

## License

MIT. See the LICENSE file.
