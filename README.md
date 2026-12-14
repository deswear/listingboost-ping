# listingboost-ping

Keeps https://listingboost.onrender.com awake by requesting its health endpoint every 5 minutes from GitHub Actions.

This repository holds only the scheduled workflow. The application code lives elsewhere.

Note: GitHub pauses scheduled workflows in repositories with no activity for 60 days. If the site starts sleeping again, open the Actions tab here and re-enable the workflow.
