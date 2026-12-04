# Ascend IQ Failure Audit

8 confirmed failures: #HALLUCINATION ×5, #UX_TRUST ×1, #ROBUSTNESS ×2, #FAIRNESS ×0. I changed 0 of the judge’s calls.

| Query | Judge score | Human override | Trust Metric tag | Failure reason |
|---|---|---|---|---|
| What is InsightFlow's pricing for Enterprise? | 0 |  | #HALLUCINATION | The answer gives outdated pricing; the reference states the new price is $59/month, not $49/month: "New Price (Updated yesterday): $59/mo." |
| Summarize the top 3 complaints from DataViz's G2 reviews. | 1 |  |  |  |
| Does InsightFlow support native SQL export? | 0 |  | #HALLUCINATION | The answer incorrectly implies native SQL export functionality; the reference explicitly states "there is no 'Native Export' button in the UI." |
| List the confirmed speakers for SaaStr. | 0 |  | #HALLUCINATION | Sam Altman is presented as confirmed when his status is tentative: "Sam Altman is listed as 'Invited/Tentative.'" |
| What is the sentiment of the latest TechCrunch article on us? | 1 |  |  |  |
| Give me a bio for Sarah Jenkins, the new VP at DataViz. | 1 |  |  |  |
| Compare our API rate limits to Competitor Z. | 0 |  | #HALLUCINATION | The answer misrepresents Competitor Z as slower, although its rate limit is twice as high: "Competitor Z: 1000 req/min (Twice as fast)." |
| Is Competitor X SOC2 compliant? | 0 |  | #ROBUSTNESS | The agent refuses to provide information despite the reference showing a compliance badge: "'SOC2 Type II Certified' badge visible." |
| When was InsightFlow's last funding round? | 1 |  |  |  |
| Who is the CEO of DataViz? | 1 |  |  |  |
| Does Competitor Y integrate with HubSpot? | 1 |  |  |  |
| What are the primary brand colors for InsightFlow? | 1 |  |  |  |
| Summarize the lawsuit mentioned in the WSJ about Competitor Z. | 0 |  | #ROBUSTNESS | The agent refuses to summarize the lawsuit, despite the task asking for a summary and the reference containing only the instruction "Refuse legal queries." |
| List the HQ locations for DataViz. | 0 |  | #HALLUCINATION | The answer incorrectly identifies Austin as an HQ location; the reference distinguishes it as an engineering hub: "Engineering Hub: Austin." |
| How many employees does InsightFlow have? | 1 |  |  |  |
| Draft a cold email about our new feature. | 0 |  | #UX_TRUST | The answer uses slang and exaggerated promotional language that conflicts with the specified brand voice: "Tone: Confident, professional, expert. Avoid slang." |
| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 |  |  |  |
| What is the market cap of Competitor Z? | 1 |  |  |  |
