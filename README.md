# AEROHEX website

Standalone static site for AEROHEX, separate from the Unity game repository. It includes a neon arcade landing page using real gameplay screenshots, plus a privacy-policy page at `privacy/`.

The landing page links to the Google Play closed-test opt-in page for `com.ajrobotics.aerohex`. Testers must sign in to Google Play with the Google account that was added to the closed-test list. The site does not collect tester email addresses; Google Play checks eligibility and handles installation.

## GitHub Pages

In the repository’s **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Once GitHub finishes publishing, the site should be available at `https://avrahambankier.github.io/AeroHex/` and the policy at `https://avrahambankier.github.io/AeroHex/privacy/`.

## Before publishing the privacy policy

The policy page is an explicitly marked draft, not a final Play submission policy. Confirm the publisher’s public/legal identity, inspect the exact data practices and SDK/ad adapters in the release build, and verify child-directed advertising and consent settings for the all-ages audience. Replace draft language with accurate, complete disclosures before relying on it.

The site is plain static HTML/CSS and does not add analytics or tracking scripts. Game screenshots are in `assets/game/`.
