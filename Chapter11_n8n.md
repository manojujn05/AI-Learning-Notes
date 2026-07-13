# n8n — Simple Notes

## 🔧 What is n8n?

n8n (short for "Nodemation") is a tool that **connects different apps together so boring, repetitive tasks happen automatically** — without you doing them by hand.

Think of it like a **flowchart you build with your mouse**. Each "node" is an app (Gmail, Slack, Google Sheets, an AI model, etc). You connect nodes together, and when something happens in one app, it triggers actions in the others.

**Example:**
Someone fills out a form on your website (**Trigger**) → n8n checks if their company is big enough to matter (**Logic**) → n8n sends an alert to your Slack channel (**Action**)

No code needed — you just drag and connect boxes.

---

## ⭐ Why people use n8n (4 reasons)

1. **Free if you self-host**
   Tools like Zapier charge more as you run more automations. n8n can run free on your own computer or server — no limits on how many workflows you run.

2. **Your data stays private**
   Since it runs on your own server, your data never goes to a third-party company. Important for healthcare, banking, or anyone handling sensitive info.

3. **Built for AI**
   n8n has ready-made blocks for AI models (like OpenAI), memory, and databases made for AI search (vector databases). You can build AI agents or chatbots visually, without writing tons of code.

4. **Low-code, but not stuck**
   If there's no ready-made button for what you want, you can drop in your own JavaScript or Python code inside a node.

---

## 🧩 Simple example to remember it by

**Goal:** Auto-reply to customer support emails using AI.

1. **Trigger:** A new email arrives in your support inbox.
2. **AI step:** n8n sends the email text to an AI model (like GPT) and asks it to draft a reply.
3. **Action:** n8n saves that reply as a draft in your inbox for a human to review before sending.

This whole thing runs automatically, every time a new email comes in — no manual work needed until the final review.

---

## 📌 Real-world use cases

- **AI support assistant** — reads emails, drafts replies with AI, saves as draft for review
- **Data syncing** — keeps a CRM, database, and Google Sheet updated with each other automatically
- **Sales & marketing** — captures a new lead, researches their company with AI, and pings the sales team on Slack

---

## 📝 Bottom line

n8n = a visual tool that **links your apps together and automates the boring stuff**, with strong support for **AI workflows** and the option to run it **free and private** on your own server.