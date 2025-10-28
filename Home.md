Welcome to the Portfolio_Projects_Tutorials wiki!

Go back through and organize each lab individually/ links to topics to learn / what I learned documentation (write up?) and run all of the labs through chat gpt to update to a check box format and easier able to copy and paste any commands

LAB IDEA:

RASP PI setup for external password manager access

Homelab Project Ideas
1. Automated Vulnerability Report Generator

Pull data from Tenable VM using pyTenable.
Filter by severity, asset group, or scan name.
Generate CSV/HTML reports with charts.

2. Unmanaged Asset Tagger

Identify assets without agents or recent scans.
Apply tags via Tenable API.
Schedule periodic checks.

3. Cloud Security Posture Monitor

Run Prowler or ScoutSuite in AWS sandbox.
Parse results with Python.
Generate compliance summaries and tag risky resources.

4. Scan Monitor & Rollover Trigger

Monitor scan status across multiple Nessus scanners.
If scan fails or times out, trigger a rollover scan.
Log results and notify via email or Slack.

5. Elastic Stack Integration

Ingest scan results or logs into Elasticsearch.
Build dashboards in Kibana for asset exposure, CVE trends, etc.

ow to Learn Efficiently
1. Start Small

Begin with one script, like pulling Tenable assets and printing them.
Use pyTenable or requests to interact with APIs.

2. Use Real Data

Your homelab gives you a safe place to test scripts with real scan results.
This makes learning more practical and relevant.

3. Leverage Resources

https://developer.tenable.com/
https://docs.python-requests.org/en/latest/
https://automatetheboringstuff.com/
YouTube channels like NetworkChuck, John Hammond, and IppSec for security scripting.

4. Ask for Help

I can walk you through any script, error, or concept.
You can also use GitHub Discussions, Reddit (r/netsec, r/learnpython), or Discord communities.