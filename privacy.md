---
title: Prior Call - Privacy Policy
---

# Privacy policy — Prior Call

Effective date: 6 December 2026  
Vendor: Aleaasanders  
Contact: shanksakagami297@gmail.com

Prior Call is a Forge app that runs on Atlassian Cloud. It checks a Jira work item against recorded decisions (Confluence pages labelled `decision`) and shows conflicts and citations.

## What the app accesses
When a signed-in user opens the panel or sidebar, or when the Prior Call agent or MCP tools run, the app reads, on that user's site and only as needed for the check:

- Jira work items: key, summary, description, labels, links, remote links and comments
- Confluence pages labelled `decision`, including title, body, labels, version and links
- People related to those pages and work items (for example owners, authors, contributors and commenters), as account IDs and display names returned by Atlassian and Teamwork Graph

The optional **Load sample data** action, which a site admin starts on purpose, creates a sample Jira project and Confluence space on that same site.

## What the app stores
**Nothing of its own.** Prior Call does not use Forge storage, does not write to an external database, and does not cache personal data for later. It processes data at request time on Atlassian infrastructure and then discards it. There is no external egress.

Jira work items and Confluence pages created by Load sample data are ordinary site content, controlled by the site's own retention and access rules.

## Sharing
The app does not send data to the vendor or to any third party. It does not use its own analytics or advertising.

## Your rights
Access, correction and deletion of site data are handled through the Atlassian site (Jira and Confluence). Uninstalling the app removes it; it leaves no app-owned store behind. Sample project PAY and space PAY can be deleted by a site admin if they are no longer needed.

## Changes
If this policy changes, the updated text will replace this document at the same URL.
