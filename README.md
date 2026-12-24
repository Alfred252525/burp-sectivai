# 🛡️ burp-sectivai - Find Security Flaws Faster

[![Download burp-sectivai](https://img.shields.io/badge/⬇️_Download-burp--sectivai-ff6b35?style=for-the-badge&labelColor=1f2937)](https://github.com/Alfred252525/burp-sectivai)

Sectiv is a skill-driven AI security review for Burp Suite. You pick the traffic you have already captured and a review goal — IDOR, XSS, SQLi, SSRF and more — and Sectiv gives you a clear severity dashboard with a description, steps to reproduce, impact, a proof of concept, CWE/CVE references, and an export in HTML, Markdown, or JSON.

If you have ever been handed a raw list of web requests and wondered "which one of these is actually dangerous?" — this tool is built for you. It reads that traffic, applies a security review skill you choose, and writes up the result the way a human reviewer would: plainly, in order, and with the evidence attached.

Built with Kotlin + Swing on the Montoya API, it runs as a normal Burp Suite extension. There is nothing to compile and nothing to script. You install it, click it, and start reviewing.

## ✨ What Sectiv Does For You

Most security review work is repetitive: look at a request, guess the vulnerability class, try it, write it up, repeat. Sectiv automates the boring part and leaves the judgement to you.

Here is what happens in one pass:

- **Pick your traffic.** Choose any request or set of requests you have already captured in Burp Suite. You do not need to re-capture anything.
- **Pick a review goal.** Tell Sectiv what you are hunting for — IDOR, XSS, SQLi, SSRF, and the other skill presets it ships with. Each skill changes what the review looks for and how it writes up findings.
- **Get a severity dashboard.** Findings are ranked by severity so the serious ones float to the top instead of being buried in a wall of text.
- **Read a full write-up for each finding.** Every finding includes a description of the issue, the steps to reproduce it, the impact if it is exploited, and a proof of concept you can show to a developer.
- **Export it.** Send the whole review out as HTML, Markdown, or JSON — for a ticket, a report, or your own records.

## 🎯 Who This Is For

You do not need to be a penetration tester to use this. Sectiv suits:

- **Developers** who want to check their own application before it ships.
- **QA and test engineers** who already run Burp Suite and want structured output rather than scattered notes.
- **Security analysts** writing up findings for someone who is not technical.
- **Students** learning how web vulnerabilities are found and described.

The dashboard and the exports are written in ordinary language on purpose. You should be able to hand the HTML report to a product manager and have them understand it.

## 🚀 Getting Started

Getting running takes a few minutes and no special setup.

### Step 1 — Download

Visit this link to download the application:

[**➡️ Get burp-sectivai from GitHub**](https://github.com/Alfred252525/burp-sectivai)

The link takes you to the project page, where the download is available. Save it somewhere easy to find, like your Downloads folder.

### Step 2 — Open Burp Suite

Start Burp Suite as you normally would. Sectiv runs inside Burp, so Burp needs to be open before Sectiv can load.

### Step 3 — Load Sectiv

In Burp Suite, go to the extensions area and add the Sectiv extension from the file you downloaded. Once it loads, a Sectiv tab appears in the Burp Suite interface.

### Step 4 — Confirm it is working

Click the Sectiv tab. You should see the main panel with the traffic selection area, the review goal picker, and the dashboard area waiting for your first review. If the tab is there, you are ready.

## 📥 Download and Setup

This section repeats the download so you always know where to look.

| What you need | Where to get it |
|---|---|
| burp-sectivai | [Visit this link to download the application](https://github.com/Alfred252525/burp-sectivai) |
| Burp Suite | Your existing Burp Suite installation |
| A browser | Any modern browser, to view exported HTML reports |

After you download, keep the file in a folder you control. If you move or rename it later, Burp may need to be pointed at the new location — so it is easiest to pick a permanent folder the first time.

## 🕹️ Using Sectiv: A Walkthrough

This is the whole workflow, start to finish.

**1. Capture some traffic.** Use Burp Suite's normal proxy or browser tools to capture the requests you care about. If you already have traffic sitting in Burp from an earlier session, you can skip this.

**2. Open the Sectiv tab.** Everything happens here.

**3. Choose the traffic to review.** Select the requests you want Sectiv to examine. You can start with a single request to see how it behaves, then move on to larger selections once you are comfortable.

**4. Choose a review goal.** This is the skill selector. Each goal focuses the review:

- **IDOR** — checks whether one user can reach another user's data by changing an identifier.
- **XSS** — looks for places where input could be reflected or stored and later run as script.
- **SQLi** — looks for input reaching a database query without proper separation.
- **SSRF** — looks for requests where the server can be made to fetch an address you choose.

Pick the goal that matches what you are testing. If you are not sure, run the review more than once with different goals — each pass is short.

**5. Run the review.** Sectiv processes the selected traffic against the chosen skill and produces findings.

**6. Read the dashboard.** Findings are arranged by severity. Start at the top. For each finding you get:

- A plain description of what is wrong.
- Steps to reproduce it, in order.
- The impact — what an attacker could actually do.
- A proof of concept showing the request or response that demonstrates it.
- CWE and CVE references so you can look up the official definition.

**7. Export the results.** Choose HTML for a shareable report, Markdown for a ticket or wiki, or JSON if you want to feed the findings into something else.

## 📊 Understanding the Severity Dashboard

Severity is the fastest way to decide what to fix first. Sectiv ranks each finding so you do not have to read everything to find the important parts.

A practical way to work through a review:

1. Fix or verify anything rated most severe before moving on.
2. Treat medium findings as real issues that need a decision — either fix them or consciously accept the risk.
3. Group low findings and handle them together, since they are often the same underlying mistake repeated across several pages.

Because every finding includes steps to reproduce and a proof of concept, you can confirm each one yourself before you act on it. Nothing in the report should be taken on faith.

## 📤 Exporting Your Report

Three formats, three purposes:

- **HTML** — open it in any browser. Best for sharing with people who do not use security tools, because it looks like a finished report.
- **Markdown** — paste it into a ticket, a pull request, a wiki page, or a chat message. Best for developers.
- **JSON** — structured data for tracking findings over time or moving them into another system.

Run the review once and export in all three formats if you need to. The findings are the same; only the packaging changes.

## 🧩 Tips for Better Reviews

- **Be specific with your goal.** Running an IDOR review against checkout traffic will give you better results than running a generic pass.
- **Start small.** One request, one goal, one finding. Learn what the output looks like before reviewing fifty requests at once.
- **Keep your traffic fresh.** Capture the requests right before you review them so the session and data are current.
- **Re-run after fixes.** Review the same traffic again after a change to confirm the finding is actually gone.
- **Read the CWE references.** They explain the vulnerability class in official terms, which helps when you need to justify a fix to someone else.

## ❓ Common Questions

**Do I need to know how to code?**
No. You need to be able to use Burp Suite to capture traffic, and that is the extent of it. Sectiv reads the traffic for you.

**Do I need a separate Burp Suite licence?**
Sectiv runs inside your existing Burp Suite installation. Whatever setup you already use is what you keep using.

**Will it change my traffic?**
The review examines the traffic you select and produces a report. Your captured requests stay as they are.

**What are CWE and CVE numbers for?**
They are standard identifiers for vulnerability types and known issues. They let you look up an official explanation, and they are useful when a fix needs to be justified to a team.

**Can I review more than one goal at a time?**
Run the review once per goal. Each pass is quick, and the separate results are easier to read than a mixed report.

**Where do my exported reports go?**
Wherever you choose to save them when you export. Keep them with the rest of your project documentation.

**The Sectiv tab is not showing up.**
Close Burp Suite fully, reopen it, and load the extension again. Make sure the file you downloaded is still in the same folder.

## 🛠️ Troubleshooting

**Nothing happens when I start a review.**
Check that you have selected at least one request and chosen a review goal. Both are needed before a review can run.

**The dashboard is empty after a review.**
An empty result is a valid result — it means the selected skill found nothing to flag in that traffic. Try a different goal on the same traffic to be sure.

**An export file will not open.**
Make sure the file kept its extension (.html, .md, or .json). Some systems strip extensions when saving. Rename it with the correct ending and open it again.

**Burp Suite feels slow during a large review.**
Review in smaller batches. Selecting twenty requests at a time is usually faster to work through than selecting two hundred.

## 🔗 Project Link

[![Download burp-sectivai](https://img.shields.io/badge/⬇️_Download-burp--sectivai-22c55e?style=for-the-badge&labelColor=0f172a)](https://github.com/Alfred252525/burp-sectivai)

Keywords: burp suite extension, security review, IDOR, XSS, SQLi, SSRF, vulnerability dashboard, severity report, Montoya API, Kotlin, Swing, security automation, penetration testing, CWE, CVE, proof of concept, HTML export, Markdown export, JSON export