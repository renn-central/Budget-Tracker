# Budget Tracker

## Sign-in setup

The page asks for a Google sign-in. The sign-in only protects your data once the rules in `firestore.rules` are published, so do all the steps.

In the [Firebase console](https://console.firebase.google.com/project/my-budget-tracker-a26d7):

1. **Turn on Google sign-in.** Authentication → Get started (first time only) → Sign-in method → Google → Enable → pick a support email → Save.
2. **Allow your website.** Authentication → Settings → Authorized domains → Add domain → `renn-central.github.io`.
3. **Back up.** Open the current tracker and use Export CSV for the months you care about. (Back up and Restore arrive with the new page.)
4. **Publish the new page** by merging the change into `main`. Wait a few minutes for GitHub Pages, open the site and sign in.
5. **Copy your user ID.** Authentication → Users → User UID next to your email.
6. **Lock the database.** Firestore Database → Rules. Copy the current rules somewhere first. Replace them with the contents of `firestore.rules`, put your user ID in place of `PASTE_YOUR_USER_ID_HERE`, and Publish.
7. **Check it.** Reload the site: your data should show. Sign in with a different Google account: it should say that account has no access.

If something goes wrong after step 6, check that the user ID matches exactly. Publishing rules never changes or deletes stored data.

The sign-in needs the page to be opened from the website, not as a file on your computer.

## Paydays (2027 only)

Each month has a **15th** and a **30th** tab (February's second payday is the 28th). A tab holds that salary and what it pays for until the next payday. January also has a **Dec 30 pay** tab for January 1 to 14. December's 30th tab runs to January 14, 2028.

Bills and daily spending go to the tab that their date falls in. Unpaid bills and unspent money move to the next tab once that payday arrives. Entries from before 2027 are not shown.

## Recurring expenses

Deleting a recurring expense (×) also removes every bill it added, including past and paid ones. Stop (⏹) ends it and keeps past bills.

Saving a change on the Recurring tab also updates the bills already added that are not fully paid. Fully paid bills stay as they were.

A recurring **Loan** expense with a number of months or an end date shows its count under each bill, such as "1/5 installment".

## Home Weekly Budget

The Home Weekly tab lists every Sunday of 2027 with who sends the grocery money, the amount, Pending or Settled, and notes.

- A week assigned to you appears in Fixed expenses as "Surallah Weekly Budget", due on that Sunday, under the category Familial Duty. Give the week to someone else and it is removed.
- Settled on this tab and Paid on the Budget tab are the same thing for your weeks. Other people's weeks never touch your Budget.
- Deleting your week's expense on the Budget tab keeps your turn in the table, with an "Add back" link.
- Each person has a color (Karene blue, Mama green, Nestor red, Kenkoi purple, Ruthsen orange), and Pending is yellow.
- Contribution Summary totals the settled amounts for each person.

## Savings

The Savings tab holds the calculator and your goals. Each goal shows as a jar or a cup that fills up as you save. An entry with the category **Savings** shows up in a goal when its note mentions the goal's name (note "Kazakhstan May 2027" goes to the goal "Kazakhstan").

- Fixed expenses count once they are fully paid. If you paid part, it counts when the carried-over rest is paid too.
- Daily and unplanned entries count as soon as you add them.
- If a note matches no goal, or names two goals, the entry waits under **Savings without a goal** until you pick one.
- To change or remove one of these, edit the entry on the Budget tab. The goal follows.

A goal can have an optional **target date**. The goal then shows about how much to save per payday (the 15th and 30th, 28th in February) to get there: what is still missing, divided by the paydays left up to that date. The payday you are in counts until you put money into that goal.

## Mama's Pension

A separate record of Mama's money. Nothing here counts as your income, spending or savings goals.

- **Pension came in** adds to Left over. **Money spent** (date, what for, amount) takes from it.
- **Put into emergency savings** moves money from Left over into Mama's emergency savings. **Used emergency savings** records what it was spent on.
- Left over carries on to the next pension.

## Categories

The Categories tab adds, renames and removes the choices for fixed and daily entries. Savings cannot be changed, because it feeds the goals.

## Starting over

"Erase everything…" at the bottom of the Budget page downloads a backup file, then removes every month, savings goal, recurring expense, weekly turn and pension entry. Your category names are kept. Close the tracker on other devices and tabs first.

## Backup and restore

- **Back up** (top of the page, or "Back up everything" at the bottom of the Budget page) downloads one `.json` file with all paydays, income, expenses, daily spending, notes, savings goals, recurring setups, category names, the weekly table and Mama's pension.
- **Restore from backup…** loads such a file. It shows what is in the tracker now next to what is in the file, and asks before replacing. It replaces everything; it does not combine. A copy of the current data downloads first.
- **Export this tab (CSV)** is for opening in a spreadsheet. It cannot be restored.

Keep backup files private: they hold your whole budget. Do not add them to this repository, which is public.
