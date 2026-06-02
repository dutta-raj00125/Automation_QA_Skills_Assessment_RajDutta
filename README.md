# Automation & QA Developer Assessment - Raj Dutta

This repository contains my submission for the Automation & QA Developer Take-Home Skills Assessment.

# Contents

### Task 1 - Web App QA & Debug Report

File: `Task1_QA_Report_RajDutta.pdf`

This report contains QA testing observations for the selected web application. It includes documented issues, reproduction steps, expected vs actual results, severity, suspected causes, and one root-cause analysis.

### Task 2 - n8n API Integration Workflow

Files:

* `Task2_Workflow_RajDutta.json`
* `Task2_README.md`
* `screenshots/workflow_canvas.png`
* `screenshots/successful_execution.png`

This workflow creates an hourly Hacker News digest using n8n. It fetches front-page Hacker News stories, keeps the top 5, enriches story details using another API call, checks a score threshold, and sends the final digest to Discord.

### Bonus Task - Uptime Monitor

Files:

* `bonus/Bonus_UptimeMonitor_RajDutta.json`
* `bonus/uptime_workflow_screenshot.png`

This optional workflow acts as a lightweight uptime monitoring system. It checks the target web application every 5 minutes using an HTTP request node, processes response metrics, and conditionally sends Discord alerts if a failure condition occurs. The workflow also includes a daily summary trigger for future monitoring extensions.

### Loom Video

Loom video explanation: https://www.loom.com/share/1460022b6b98452cb73fff7e8439e196
