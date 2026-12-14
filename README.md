# Touchline — FC Mobile career tracker

A static single-page app designed for GitHub Pages. It tracks match results, player appearances, goals, assists and position-aware performance ratings. Player transfers update their current club while retaining the full match record; former players remain available under **All-time**.

## Firebase project

The site is already wired to the Firebase web app **Touchline GitHub Pages** in project `touchline-fc-mobile-tracker`. Email/Password sign-in is enabled. Cloud Firestore Standard is provisioned in Mumbai (`asia-south1`) on the no-cost Spark plan.

Published Firestore rules keep accounts separate: a signed-in user can read and write only documents under their own `users/{uid}` path. Firebase's web app config is included in the static code; it identifies the project and is not a service credential.

When the GitHub Pages site is published, add its host name to **Firebase Console → Authentication → Settings → Authorized domains**. GitHub Pages URLs use `<owner>.github.io`; if using a custom domain, add that domain too.

## Publish on GitHub Pages

The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. Push the site to a repository's `main` branch, then open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. The workflow publishes the repository root on each push.

## Rating model

Ratings use a 1.0–10.0 scale, starting near 6.1–6.2. The score adjusts for the match result and goal difference, then weights recorded goals differently for attackers, midfielders, defenders and goalkeepers. Assists, clean sheets, goalkeeper saves, tackles, key passes, errors and player of the match also affect the score. These are tracking estimates, not official FC Mobile ratings.

## Data

After sign-in, career data syncs to `users/{uid}/data/career` in Firestore. An unsigned preview saves locally in the browser. Each signed-in account has its own browser cache. Use **Export backup** and **Import backup** to move a career. Backup files include match records, so keep them private.
