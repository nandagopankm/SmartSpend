# SmartSpend for Android

Track everyday spending, split a purchase with friends and see how credit card purchases, payments and refunds affect your monthly totals.

**[Download SmartSpend 2.3 Full APK](https://github.com/nandagopankm/SmartSpend/releases/download/v2.3/SmartSpend-2.3.apk)** · [Suggest a change](https://github.com/nandagopankm/SmartSpend/issues/new?template=suggestion.md) · [Report a bug](https://github.com/nandagopankm/SmartSpend/issues/new?template=bug.md)

Android 13 or newer · 54.9 MiB · Preview build · [SHA-256 checksum](SHA256SUMS.txt)

## Try it in five minutes

1. Download the APK on a test device. Keep Play Protect enabled. If installation is blocked, stop and report the warning.
2. Start with manual entry and sample data. Record an ₹800 credit card purchase, a ₹250 bill payment and a ₹100 refund against the same test card.
3. Check the card summary. With no previous balance, the estimated amount outstanding should be ₹450. Was it easy to see why?
4. Try splitting an expense, switching to dark mode or comparing the calendar and yearly reports. Tell us where you got stuck.

## What changed in 2.3

- Merge transactions from an encrypted SmartSpend backup. Review the import count before confirming. Existing settings are preserved.
- Yearly reports group historical transactions by year.
- Switching from a card bill or refund to income or a self-transfer clears the previous card action.

Back up your data before updating. Package `com.smartspend.app` · version code 5. This preview uses an Android debug signing certificate. Future builds signed with a different key may require a reinstall. Keep backups outside the app.

## Permissions and privacy

The Full edition supports SMS and payment notification imports, receipt text recognition and manual transactions. SMS, contacts and notification access can expose private information. Leave optional permissions off when testing manual entry. The app also requests network access and supports online features such as currency rates and Gemini. Use synthetic examples and leave personal API keys out of preview testing.

## Help improve SmartSpend

Use [Issues](https://github.com/nandagopankm/SmartSpend/issues) to describe one change at a time. Share the screen name, what you tried and what you expected. Screenshots with fictional data are welcome. Issues are public. Never upload real bank messages, receipts, account details, backups, passwords or API keys.

This repository distributes the Android APK and collects feedback. It does not include the Android Studio project.
