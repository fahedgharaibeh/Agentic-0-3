# SKILLS.md — Sales
<!--
    This is your Sales SKILLS.md.
    Do not overwrite your files from the previous projects.
    You now have 4 SKILLS.md files total.

    Fill in each section as you complete the exercises.
    Raw data (test results, prompts pasted) goes in README.md.
    This file is for your insights, decisions, and reflections only.
-->

## Data vs Invention
<!--
    Fill this in after Exercise 00.
    The Test A and Test B results go in README.md — not here.
-->

**Which specific details appeared in Test B, and why it is more effective (3 sentences):**
Test B explicitly referenced Sophie Nguyen's role as Operations Manager, her company MediCare Solutions, their reliance on Excel and paper-based patient records, and the upcoming Q3 audit. Grounding the email in real context makes it immediately relevant to a busy recipient instead of reading like a copy-pasted mass template. As a result, it establishes credibility faster and gives Sophie a clear reason to reply.
**What would happen without "Do not invent" (1 sentence):**
Without that constraint, the model could fabricate unverified claims—such as fake compliance certifications, invented ROI numbers, or assumptions about their current vendor—which would damage trust during outreach.
---

## Reading the Room
<!--
    Fill this in after Exercise 01.
    The two Step 2 results go in README.md — not here.
-->

**What changed, and why "do not invent" matters in sales (2 sentences):**
Adding the system prompt tightened the email around a centralized-records angle and kept the phrasing anchored strictly to the provided CRM fields, though the model still avoided explicitly acknowledging any missing field because none were absent in this first profile. In sales, enforcing a no-invention rule protects credibility and trust, since inventing features, timelines, or claims can backfire with a prospect.
---

## First Email
<!--
    Fill this in after Exercise 02.
    The system prompt and user prompt template go in README.md — not here.
-->

**What the email would look like without the client data (2 sentences):**
Without passing the client profile, the email would collapse into a generic, interchangeable sales template with placeholders or vague claims about "streamlining workflows" and zero real context. It would also fail the core outreach constraints—no verified name, no real pain points or timeline, and a high risk of hallucinated details.
---

## Three Clients No Excuses
<!--
    Fill this in after Exercise 03.
    Which client was hardest and what you added to the system prompt go in README.md.
-->

**How the AI handled the uncertainty, and whether the email still felt natural (2 sentences):**
When running across all three clients, the third incomplete profile exposes why strict no-invention rules matter—without verified contact, company, or pain-point fields, the model should flag missing data or request clarification rather than fabricating an identity or timeline. In automated sales outreach, catching missing fields before sending protects brand credibility and prevents embarrassing or legally risky mistakes.
**3 tips for personalized content from data:**
1. Ground every draft in verified fields only—reference real pain points, roles, or deadlines from `clients.txt` and never invent facts when data is missing.
2. Keep profiles concise and structured so prompts stay within token limits and pass only the fields needed to personalize the message.
3. Validate edge cases in batches (like incomplete or unknown prospects) so your system prompt flags missing info or asks for clarification instead of sending a generic or fabricated email.
