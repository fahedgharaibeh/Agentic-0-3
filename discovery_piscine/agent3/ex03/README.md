# Exercise 00 — Data vs. Invention

## Data vs Invention

### Test A (no data, generic prompt)
Hi [First Name],

Healthcare teams are under constant pressure to balance patient care with growing administrative workloads—and disconnected software usually makes that harder, not easier.

At [Company Name], we help organizations like [Prospect's Organization] streamline [specific workflow, e.g., scheduling, billing, or patient intake] while staying fully compliant. Teams using our platform typically see [specific metric, e.g., a 30% reduction in manual data entry] within the first few months.

Would you be open to a quick 15-minute call next week to see if this could be a fit for your team?

Best,

[Your Name]

[Your Title], [Company Name]

[Phone Number] | [Website URL]

## Reading the Room

### Step 2 — Without system prompt
I drafted this for you.

To:
Subject: Centralized patient data solution before your Q3 audit

Hi Sophie,
As Operations Manager at MediCare Solutions, you are overseeing a 120-employee healthcare organization currently relying on Excel and paper-based patient records.
Not having a centralized patient data system creates a heavy manual workload for your team.
Since you are looking for a solution before your Q3 audit, I would love to connect.
Would you be open to a brief call to discuss next steps?

### Step 2 — With system prompt
I drafted this for you.

To:
Subject: Centralizing patient records before your Q3 audit

Hi Sophie,

As the Operations Manager at MediCare Solutions, managing patient data across Excel and paper-based records creates a heavy manual workload without a centralized system.
With a team of 120 employees, streamlining this process is essential before your upcoming Q3 audit.
Our team helps healthcare organizations replace fragmented manual records with a centralized patient data system.
Would you be open to a brief call this week to discuss how we can support MediCare Solutions before your Q3 audit?
### Test B (with real data)
Hi Sophie,

As Operations Manager at MediCare Solutions, managing patient data across Excel and paper-based records creates a heavy manual workload—especially with your Q3 audit approaching.

Our software helps healthcare organizations of your size replace fragmented spreadsheets and paper files with a single, centralized patient data system. This cuts down on manual entry and makes pulling accurate records for audits straightforward.

Would you be open to a quick 15-minute call next week to see if this could be a fit for your team before Q3?

Best,

[Your Name]

[Your Title], [Company Name]

[Phone Number] | [Website URL]

## First Email

### SYSTEM_PROMPT
```text
You are a B2B sales representative at a software company writing concise outreach emails.
Follow these rules strictly:
- Address the prospect by name when available.
- Reference at least 2 specific details explicitly present in the profile.
- Never invent facts, metrics, features, timelines, or claims not in the profile.
- If a field is missing or unknown, acknowledge it naturally without guessing.
- Keep the email between 5 and 8 lines maximum.
- End with a clear call to action.
```

### USER_PROMPT_TEMPLATE
```text
Here is the client profile:

{client_profile}

Write a 5 to 8 line outreach email to this contact.
Reference at least 2 specific details from the profile, avoid inventing anything, and end with a clear call to action.
```

## Three Clients

Processed all client profiles in `clients.txt` automatically by updating the `if __name__ == "__main__":` loop in `outreach.py` to iterate over every client and generate all cards in `index.html` in a single run:

```python
emails = []
for client in clients:
    user_prompt = USER_PROMPT_TEMPLATE.format(client_profile=client)
    result = call_ai(SYSTEM_PROMPT, user_prompt)
    emails.append(result)

generate_html(emails)