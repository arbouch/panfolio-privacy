# Panfolio Privacy Policy

Effective date: December 9, 2026

Panfolio ("the app", "we", "us") is a local-first recipe manager published by the Panfolio developer. This policy explains what information the app handles, why, and the choices available to you. Contact: https://github.com/arbouch.

## Summary

- Your recipes, cookbooks, grocery lists, meal plans, weight entries, water logs, and health goals are stored on your device. We do not operate an account system or a recipe cloud.
- The app does not require an account and does not include analytics, crash-reporting, or advertising SDKs other than Google AdMob on Android and iOS.
- Imports fetch the page or post you choose. If the app is built with a self-hosted scraper, that URL is sent to the scraper endpoint configured by the app operator.
- On Android and iOS, ads are provided by Google AdMob. You can manage ad personalisation in the app's Settings and in your device settings.
- Health and nutrition features are estimates for general wellness. They are not medical advice.

## Information stored on your device

The app stores the content you create or import, including recipe text, photos you select, cookbooks, grocery lists, meal plans, weight entries, water logs, and health goals. This content is kept in local app storage using SQLite on mobile/desktop and browser storage on the web. It is not uploaded to us.

Backups are created only when you export them. The exported file contains your recipes, grocery lists, meal plans, cookbooks, and health data in plaintext JSONL. You choose where to save or share it. Protect that file accordingly.

## Imports

When you import from a URL, social post, photo, or voice note:

- The app may request the page directly from the website you chose. That website receives your request and may see your IP address and request headers under its own privacy policy.
- If the build is configured with a self-hosted Scrapling service, the recipe URL and request are sent to that endpoint so it can fetch the page. The endpoint is operated by the app publisher or deployer, not by a Panfolio account service.
- Social imports may use public metadata and public oEmbed endpoints from the relevant platform.
- Photo text recognition uses the on-device OCR capability where available. Selected photos are processed to extract recipe text; they are not uploaded to us.
- Voice input uses the operating system's speech-recognition service. Depending on your device and settings, that service may process audio on device or through the platform provider. The confirmed recipe text is stored locally.

Imported content is saved only after you review and confirm it.

## Advertising

On Android and iOS, the app shows a limited number of banner and interstitial ads through Google AdMob. Google and its partners may collect or receive device identifiers, advertising identifiers, approximate location derived from network information, and ad interaction data to provide, measure, and improve ads. This may involve tracking across apps or websites as defined by Apple.

- Where required, a Google-certified consent message is shown before ads are requested, and you can change your choices from Settings.
- On iOS, the app asks for App Tracking Transparency permission before using tracking identifiers. If you decline, ads are requested without tracking permission.
- Ads are not shown during onboarding, imports, health and goal screens, settings, cooking mode, dialogs, or error states.
- Ads are disabled on the web and desktop builds.

Google's handling of ad data is described in the Google Privacy Policy: https://policies.google.com/privacy and Google's advertising technologies page: https://policies.google.com/technologies/ads.

## Information we do not collect

We do not collect or maintain on our own servers:

- Your name, email address, phone number, or postal address.
- Account credentials, contacts, precise location, health records, or payment information.
- Recipes, photos, grocery lists, meal plans, or backups.
- Analytics events, crash logs, or advertising identifiers.

We do not sell personal information.

## Sharing

We share information only in these limited cases:

- With Google AdMob and its partners for advertising, as described above.
- With the website or self-hosted scraper you direct the app to contact during an import.
- With your chosen destination when you share, export, or open a retailer link.
- When required by law or to protect rights and safety.

## Retention and deletion

Local content remains until you delete it in the app, clear the app's storage, or uninstall the app. Uninstalling removes local app data, subject to operating-system backup behaviour. Because we do not hold an account or a server copy, there is no server-side account deletion process. If you believe we hold personal information about you, contact us at https://github.com/arbouch.

You can delete individual recipes, cookbooks, grocery lists, and weight entries in the app. You can replace all local data by importing a backup. Backups you exported remain wherever you saved them until you delete them.

## Security

Imports and ad requests use HTTPS. Local data is protected by your device's app sandbox. Backups are not encrypted by the app, so store exported files securely. No method of transmission or storage is completely secure.

## Children

Panfolio is not directed to children under 13 and does not knowingly collect personal information from children. Ads are not configured as child-directed. If you believe a child has provided personal information to us, contact us at https://github.com/arbouch.

## Health disclaimer

Nutrition estimates, calorie targets, macro targets, weight trends, and water goals are for general wellness and educational purposes only. They are not medical advice, diagnosis, or treatment. Consult a qualified health professional before making dietary or health decisions. Do not use the app as a substitute for professional care.

## Your privacy rights

Depending on where you live, you may have rights to access, correct, delete, or restrict processing of personal information, and to object to targeted advertising. Because the app does not maintain an account or server-side personal data store, most requests are fulfilled by managing or deleting data on your device and by changing ad-personalisation choices. For other requests, contact us at https://github.com/arbouch. You can also use the privacy choices in Settings and your platform's ad settings.

## International transfers

Advertising data may be processed by Google in countries outside your own under Google's safeguards. Local app content is not transferred by us.

## Changes

We may update this policy as the app changes. The effective date will be updated and the new policy will be made available at https://arbouch.github.io/panfolio-privacy/.
