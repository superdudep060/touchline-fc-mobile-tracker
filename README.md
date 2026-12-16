# Touchline — FC Mobile career tracker

A static single-page app designed for GitHub Pages. It tracks match results, starting XIs by formation, substitutes used, goals, assists and position-aware ratings. Only starters and marked substitutes receive a match rating. Transfers retain the full match record; former players remain available under **All-time**.

## Firebase project

The site is already wired to the Firebase web app **Touchline GitHub Pages** in project `touchline-fc-mobile-tracker`. Email/Password sign-in is enabled. Cloud Firestore Standard is provisioned in Mumbai (`asia-south1`) on the no-cost Spark plan.

Published Firestore rules keep accounts separate: a signed-in user can read and write only documents under their own `users/{uid}` path. Firebase's web app config is included in the static code; it identifies the project and is not a service credential.

The published site is available at https://superdudep060.github.io/touchline-fc-mobile-tracker/. Its host (`superdudep060.github.io`) is authorized in Firebase Authentication. Add any custom domain there before using it for sign-in.

## Publish on GitHub Pages

GitHub Pages serves the repository root from the `main` branch. In **Settings → Pages**, select **Deploy from a branch**, then choose `main` and `/(root)`. New commits to `main` publish automatically.

## Rating model

Ratings use a 1.0–10.0 scale. Each match score starts at 6.0 and adjusts for result, goal difference, and player stats. Match context is weighted by position: pass accuracy and possession affect midfielders most, while shots and shots on target affect attackers most. Goalkeepers receive a +1.5 clean-sheet boost. Season awards show the top scorer, top assister, and MVP (highest average match rating among players with appearances). These are tracking estimates, not official FC Mobile ratings.

## Data

After sign-in, career data syncs to `users/{uid}/data/career` in Firestore. An unsigned preview saves locally in the browser. Each signed-in account has its own browser cache. Use **Export backup** and **Import backup** to move a career. Backup files include match records, so keep them private.
