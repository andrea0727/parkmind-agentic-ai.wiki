<html><head></head><body><h1>ParkMind — Wiki</h1>
<p>ParkMind is a multi-agent AI system that plans a guest's day at a theme park, keeps that plan valid as conditions change (wait times, ride status, weather), and proposes explainable replans always with the guest's approval before anything changes.</p>
<p>This wiki holds the deeper technical and process documentation. For a quick overview, see the <a href="https://github.com/andrea0727/parkmind-agentic-ai/blob/main/README.md">repo README</a>.</p>
<h2>Where to look</h2>
<ul>
<li>[[Architecture]] — system diagram, agent roles, why LangGraph</li>
<li>[[Data Sources &amp; APIs]] — Open-Meteo, ThemeParks.wiki, MediaWiki Action API</li>
<li>[[Quality &amp; Testing]] — the four QA checks (Hallucination Detection, Business Rule Validation, Memory & Session Isolation and Guest Alignment) and their realistic scope</li>
<li>[[Team &amp; Workflow]] — roles, agile process, how we work as a team</li>
</ul>
<h2>Quick facts</h2>

| | |
|---|---|
| **Scope (v1)** | Single park · one-day plan · real-time replanning · human-in-the-loop approval |
| **Out of scope (for now)** | Multiple parks · lodging · dining reservations · paid skip-the-line |
| **Framework** | LangGraph |
| **Course** | Agentic AI Engineering (MED-42) |
| **Team** | Johanna Andrea · Sebastián Toro · Santiago Isaza |


<h2>Status</h2>
<p>🚧 In development...</p></body></html>