# SCLOM WhatsApp Sender

Responsive campaign workspace frontend for preparing WhatsApp Business messaging campaigns.

## Current status
- Static dashboard suitable for GitHub Pages.
- CSV contact import with basic international phone validation and duplicate checks.
- Campaign composer and local draft preview.
- No messages are sent; provider integration is intentionally disabled.
- Data is currently held in browser memory and is cleared when the page is refreshed.

## Deploy
Open **Settings → Pages**. Select **GitHub Actions** if the deployment workflow is available, or choose **Deploy from a branch → main → /(root)**. Save and wait for the Pages URL.

## WhatsApp integration
Automated sending requires an approved WhatsApp Business Platform/API provider and a secure backend. GitHub Pages cannot run the Express backend or safely store provider credentials. Never commit access tokens or secrets. Obtain recipient opt-in, honor opt-outs, and use approved templates where required by WhatsApp policy.

This dashboard does not use unofficial WhatsApp Web automation and does not send messages.
