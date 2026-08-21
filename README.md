# AI-Cold-Email-Outreach-Follow-Up-Automation-n8n## &#x20;AI Cold Email Outreach & Follow-Up Automation — n8n

Built an automated **n8n cold email outreach system** that manages initial emails and follow-ups using **Google Sheets + Gmail**, with automatic placeholder replacement and reply detection.

### 🚀 Key Features

-  ⏰ Runs automatically every hour 
-  📊 Reads contact data from Google Sheets 
-  📧 Sends personalized initial emails through Gmail 
-  🧩 Dynamically replaces placeholders like `{name}` and `{company}` 
-  🔁 Automatically manages multi-step follow-up sequences 
-  📅 Supports configurable follow-up delays, e.g. Day 0 → Day 3 → Day 8 
-  💬 Detects whether the recipient has replied 
-  🧵 Continues existing Gmail threads for follow-ups 
-  🚫 Avoids sending emails on weekends 
-  📝 Updates the `first_emailed` date in Google Sheets 
-  🔐 Uses n8n credentials for Gmail and Google Sheets authentication 

### 🔄 Workflow

```
Schedule Trigger
```

      ↓

Weekend Check

      ↓

Settings

      ↓

Email Sequence

      ↓

Google Sheets Contacts

      ↓

Check First Email

      ↓

Personalize Message

      ↓

Send Initial Email

      ↓

Update Contact Status

        ↓

Existing Gmail Threads

        ↓

Decode Messages

        ↓

Classify Threads

        ↓

Check Follow-Up Due

        ↓

Prepare Reply

        ↓

Send Gmail Follow-Up

### 🧩 Main n8n Nodes

- **Every hour** — Starts the automation hourly 
- **Don't email on weekends** — Prevents weekend outreach 
- **Settings** — Stores campaign configuration 
- **Get emails** — Reads contacts from Google Sheets 
- **Email sequence** — Defines the outreach sequence 
- **To email?** — Checks whether an initial email should be sent 
- **Prepare first message params** — Builds the first email 
- **Package placeholder values** — Collects personalization data 
- **Fill message placeholders** — Replaces `{name}`, `{company}`, etc. 
- **Compose message** — Creates the final HTML email 
- **Send new message** — Sends the initial email through Gmail 
- **Get previous message threads** — Finds existing campaign threads 
- **Get thread details** — Retrieves Gmail thread information 
- **Decode messages** — Extracts email content 
- **Classify threads** — Determines whether a follow-up is required 
- **Next message due?** — Checks the follow-up schedule 
- **Prepare reply params** — Prepares the Gmail reply 
- **Reply to message** — Sends the follow-up inside the existing thread 
- **Update last contacted time** — Updates Google Sheets tracking data 

### 📅 Example Email Sequence

```
Day 0
```

↓

Initial personalized email

Day 3

↓

Follow-up email

Day 8

↓

Final follow-up

### 🛠️ Tech Stack

```
n8n
```

Google Sheets API

Gmail API

JavaScript

HTML

Workflow Automation

### 🎯 Project Focus

**AI/Automation Engineer skills demonstrated:**

`n8n Automation` • `API Integration` • `Gmail Automation` • `Google Sheets Automation` • `Email Personalization` • `Workflow Logic` • `JavaScript` • `Conditional Routing` • `Follow-up Automation` • `Data Transformation` repsotitielshwo
