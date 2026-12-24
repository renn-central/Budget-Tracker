# Budget Tracker

## Sign-in setup

The page asks for a Google sign-in. The sign-in only protects your data once the rules in `firestore.rules` are published, so do all the steps.

In the [Firebase console](https://console.firebase.google.com/project/my-budget-tracker-a26d7):

1. **Turn on Google sign-in.** Authentication → Get started (first time only) → Sign-in method → Google → Enable → pick a support email → Save.
2. **Allow your website.** Authentication → Settings → Authorized domains → Add domain → `renn-central.github.io`.
3. **Back up.** Open the tracker and use Export CSV for the months you care about.
4. **Publish the new page** by merging the change into `main`. Wait a few minutes for GitHub Pages, open the site and sign in.
5. **Copy your user ID.** Authentication → Users → User UID next to your email.
6. **Lock the database.** Firestore Database → Rules. Copy the current rules somewhere first. Replace them with the contents of `firestore.rules`, put your user ID in place of `PASTE_YOUR_USER_ID_HERE`, and Publish.
7. **Check it.** Reload the site: your data should show. Sign in with a different Google account: it should say that account has no access.

If something goes wrong after step 6, check that the user ID matches exactly. Publishing rules never changes or deletes stored data.

The sign-in needs the page to be opened from the website, not as a file on your computer.

## Starting over

"Erase everything…" at the bottom of the Budget page downloads a backup file, then removes every month, savings goal and recurring expense. The app cannot load a backup back in. Close the tracker on other devices and tabs first.
