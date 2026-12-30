# App Launch Checklist for the App Store and Google Play

A free, practical checklist to run before you submit a mobile app, plus what to do if it gets rejected and a plan for launch week. Maintained by [Muneeb Rana](https://github.com/RanaMuneeb9), an iOS and Android developer, under Xtra App Studios.

**[Download the checklist as a PDF](Free-App-Launch-Checklist.pdf)** (4 pages, printable, with checkboxes)

## What's in the checklist

- **App Store pre-submission:** account and build, accounts and login, privacy, purchases, listing and review information.
- **Google Play pre-submission:** account and testing, build and declarations, listing and release.
- **If your app is rejected:** how to capture the message, understand each cited rule and decide whether to answer, fix, clarify or appeal.
- **Launch week:** what to prepare before launch, and what to check on launch day and during the first week.

Store rules change. When an item depends on a version or a limit, confirm it on Apple's or Google's current documentation. Prepared December 30, 2026.

---

## App Store pre-submission

### Account and build

- [ ] Apple Developer Program membership is active and the latest agreements are accepted.
- [ ] Paid Apps agreement, banking and tax details are complete if you sell anything.
- [ ] The build uses the Xcode and SDK versions Apple currently requires for uploads.
- [ ] Version and build numbers are correct and higher than the last upload.
- [ ] The release build was tested on a real device from a fresh install.
- [ ] No crashes, placeholder text, test data or debug screens in the main flows.
- [ ] The backend is live and reachable, and every link in the app opens the right page.
- [ ] The export compliance (encryption) question is answered.

### Accounts, privacy and purchases

- [ ] If login isn't essential, people can use the app without an account.
- [ ] A demo account that won't expire, with realistic sample data, is in App Review Information.
- [ ] If people can create an account, they can delete it inside the app.
- [ ] The privacy policy URL is set in App Store Connect and linked inside the app.
- [ ] App Privacy details are complete and include data collected by third-party SDKs.
- [ ] Every permission prompt explains why the app needs that access.
- [ ] Digital features are unlocked with in-app purchase, and the products are submitted with this version.
- [ ] Restore Purchases works, and the paywall clearly shows the price, billing period and what is included.
- [ ] Terms of Use and Privacy Policy links are on the paywall.

### Listing and review information

- [ ] App name, subtitle and keywords are within Apple's limits.
- [ ] No competitor names, trademarks, prices or claims you can't back up in the metadata.
- [ ] Screenshots show the app in use and match the sizes App Store Connect asks for.
- [ ] The support URL leads to real contact information.
- [ ] Review notes explain what the app does and how to reach its main features.
- [ ] Contact name, email and phone number are filled in.
- [ ] Release option is set. Manual release is a safe choice for a first launch.

## Google Play pre-submission

### Account and testing

- [ ] Developer account verification is complete.
- [ ] The package name is final. It can't be changed later.
- [ ] The upload key is backed up somewhere safe.
- [ ] If your personal developer account is subject to the closed testing requirement, the required number of testers stayed opted in for the full required period.
- [ ] Tester feedback and the changes you made are written down for the production access questions.
- [ ] The pre-launch report has been checked for crashes and warnings.

### Build and declarations

- [ ] The app is uploaded as an Android App Bundle.
- [ ] The target API level meets Google Play's current requirement.
- [ ] versionCode is higher than every previous upload.
- [ ] Unused permissions are removed from the manifest, including ones added by libraries.
- [ ] The privacy policy is a public web page, linked in the listing and inside the app.
- [ ] The Data safety form is complete, includes SDK data, and matches the privacy policy.
- [ ] The ads declaration, content rating and target audience are accurate.
- [ ] Sign-in details are provided for any restricted part of the app.
- [ ] If people can create an account, account deletion works in the app and through a web link.
- [ ] Nothing is left under "Needs attention" in App content.

### Listing and release

- [ ] App name, short description and full description are within Google Play's limits.
- [ ] No keyword stuffing, ranking claims or price claims in the listing.
- [ ] The icon, feature graphic and phone screenshots meet the required sizes.
- [ ] Purchases were tested with a license tester, and the paywall shows cost and renewal terms.
- [ ] Countries, release notes and the release track are set.
- [ ] Changes are sent for review from Publishing overview.

## If your app is rejected

- [ ] Save the full rejection message, including screenshots and attachments.
- [ ] Note the version, build number and any device or OS version the reviewer mentions.
- [ ] List each guideline or policy cited, one per line.
- [ ] Read the full text of each cited rule, not just its title.
- [ ] Write down every question the reviewer asked.
- [ ] Decide for each issue: answer it, fix it, clarify it, or appeal it.
- [ ] Work out where each fix lives: review notes, store listing, console settings, server, or the app itself.
- [ ] Don't resubmit until every issue has a plan.
- [ ] In your reply, say exactly what changed and where the reviewer can see it.
- [ ] Appeal only when you believe the rejection is based on a misunderstanding, and explain why with evidence.

## Launch week

### Before launch

- [ ] Approved builds are ready, ideally held for manual release.
- [ ] Your website or landing page links to the live store pages.
- [ ] Crash reporting and analytics are confirmed in the release build.
- [ ] Announcement posts and a short demo recording are ready.
- [ ] You have a list of places to share, and you have read each one's rules.

### Launch day and the first week

- [ ] Install the live app from each store and run through onboarding and the main feature.
- [ ] Confirm purchases, ads and analytics work in production.
- [ ] Check the live listing on a phone.
- [ ] Tell testers and your list, and share in one or two relevant communities.
- [ ] Reply to every review and support email.
- [ ] Check crash reports and fix blocking bugs quickly.
- [ ] Write down which channels brought installs.
- [ ] After two to four weeks, review your keywords and make one listing improvement.

---

## Full kits

This checklist is a condensed version. If you want the detailed versions, these kits add longer checklists, guides, editable templates and spreadsheet trackers:

| Kit | What it adds | Link |
| --- | --- | --- |
| Indie App Launch Kit | 17-page guide, 5 checklists with 211 items, listing and rejection templates, 15-tab launch workbook | [Gumroad](https://muneebran2.gumroad.com/l/indie-app-launch-kit) |
| App Store Rejection Fix Kit | Rejection triage, reply, appeal and resubmission templates, rejection tracker | [Gumroad](https://muneebran2.gumroad.com/l/app-store-rejection-fix-kit) |
| Google Play Closed Testing Kit | Tester invites, reminders, feedback forms, production access answers, 14-day tracker | [Gumroad](https://muneebran2.gumroad.com/l/google-play-closed-testing-kit) |
| ASO Keyword and Listing Planner | Keyword research, listing drafts, weekly ASO review | [Gumroad](https://muneebran2.gumroad.com/l/aso-keyword-listing-planner) |
| Mobile Coding Rules Pack | Project rules for Flutter, SwiftUI and Kotlin Compose, review and release prompts | [Gumroad](https://muneebran2.gumroad.com/l/mobile-coding-rules-pack) |
| Flutter + Firebase Starter App | Flutter project with sign-in, Firestore, push notifications, AdMob and paywall hooks | [Gumroad](https://muneebran2.gumroad.com/l/flutter-firebase-starter) |

## Contributing

Found an item that is out of date or missing? Open an issue with a link to the official Apple or Google page.

## License

The checklist is free to use and share as a whole. Please don't resell it. See [LICENSE](LICENSE).

Independent resource, not affiliated with Apple or Google. No checklist can guarantee approval.
