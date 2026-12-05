# Worked examples

These anonymized cases come from real first releases of two Android marketplace apps that are now live on Google Play. App names, URLs, credentials and business details have been removed. They show **how evidence from the actual app changes a Play Console answer**. Do not copy them as defaults for a different app.

## Example A: B2B marketplace (Expo, phone + PIN login)

**Stack and release.** Expo Android app with an Express/Prisma backend and a separate marketing website. Version 1.0.0 (code 1). The release checks were a full mobile test suite, APK and AAB signature checks, the standalone app on a 4 KB page-size emulator and AAB splits on a 16 KB emulator, all against the production API.

| Console section | Answer and the evidence behind it |
| --- | --- |
| App access | **Yes, restricted.** Login uses a phone number and a reusable 8-digit PIN. A dedicated reviewer account with terms accepted and both buyer and seller access went into the private credential fields. |
| Ads | **No.** The shipping build has no advertising SDK. |
| Advertising ID | **No.** The merged manifest of the API 36 bundle omits the `AD_ID` permission. Packaged dependencies and code show no identifier client. |
| Content rating | **All Other App Types.** User-generated content is the primary source, with blocking and reporting. Online content is **Yes** because seller listings, photos and descriptions load from the server. Precise location, digital goods, rewards and web search are all **No**. Resulting ratings: Teen (North America), PG (Europe), 12+ elsewhere. |
| Target audience | **18 and over.** |
| Data safety 1–2 | Collects data **Yes**, encrypted in transit **Yes**, account creation **Username and password**. A phone number counts as a username and a PIN counts as a password. Partial deletion is **Yes** because individual entries and profile photos can be removed while the account stays active. |
| Data safety 3–4 | 16 data types across 8 categories. Less obvious items: a manually entered city (not GPS location), physical deal history (not payment info), quote messages, catalog searches that the proxy logs, Android media playback diagnostics and security identifiers. |
| Data safety 5 | The Preview matched 16 collected and 7 shared types only **after** the privacy policy was updated to cover search logs, review transaction details and optional playback diagnostics. |
| Financial features | **My app doesn't provide any financial features.** The app handles quotes for physical goods, and buyers and sellers arrange payment directly. |
| Health / Trader status | Health **No**. Trader **Yes**, using an app-specific terms URL verified anonymously over HTTPS. |
| Store listing | Category **Shopping**. Screenshots were converted to 24-bit RGB PNG and checked pixel for pixel against the original captures. |
| AI asset declaration | The icon was adapted and the feature graphic and description were drafted with AI help, so they were labelled. Native-form screenshots were not. One screenshot showed artwork from a third-party designer, and its origin needed a separate check. |
| Release | Production full rollout plus the same version on a closed test track, with managed publishing off. The public storefront for the target country later returned HTTP 200 with an **Install** button. |

**Lesson:** a public account-deletion page that opened (HTTP 200) still failed to *submit* through the branded domain. Test the form on the production domain, not just the page load.

## Example B: Consumer marketplace with guest browsing (embedded YouTube guides)

| Console section | Answer and the evidence behind it |
| --- | --- |
| App access | **Yes.** The app opens as a guest. Posting a listing is the first action that asks for login. Staff roles (moderator, rate administrator) were exposed to the reviewer through an **isolated practice backend**, so review activity could not touch production data. One private additional-information field held both staff logins and their navigation paths, checked against the character limit. |
| Ads | **Yes**, even though the owner's YouTube channel is *unmonetized*. YouTube can still place ads on embedded videos. |
| Content rating | Bundled content **No** (photos and articles reviewed). UGC **Yes**. Online content **Yes** (live listings and prices). Violence **No** after reviewing seller listings. |
| Target audience | Under-13 groups were disabled because the rating was Teen. The choice was **18 and over** for an audience of adult buyers and dealers. |
| Data safety | 14 data types. Less obvious items: the basename of an uploaded photo travels with the file, guest searches land in request logs, and the embedded YouTube player and Android WebView can send data to Google. |
| Account deletion | The company had no inbox for deletion requests, so it shipped self-service deletion in the app and on the website with PIN verification and an explicit confirmation step. It was tested with disposable sellers: cancel, repeat, linked listings and photos deleted, sessions revoked, safe re-registration, and other sellers' records untouched. |
| Financial features | **None.** The app has physical listings and an indicative metal-price calculator. |
| Store listing | Tablet slots were required. Portrait 7-inch and landscape 10-inch captures were made on tablet emulators. **Inspect every image yourself.** Two passing UI-test captures still showed a loading spinner. |
| App Links | Play's quantum-ready signing listed **three** SHA-256 certificates, while the generated snippet showed only one. `assetlinks.json` had to list all three, and each was verified with Google's Digital Asset Links API. |
| Advertising ID | A pre-review check flagged **Incomplete advertising ID declaration**. The answer, **No**, was completed against the existing API 37 bundle without a new upload. |
| Privacy policy | The policy was served on the web and bundled offline. Changing the bundled copy required a new version code. |
| Publishing | The storefront returned 404 while **Changes in review** showed the Production row and managed publishing was **on**. The **Last published** date in the header referred to older activity. The next step was to wait for approval and then choose **Publish changes**. |

## Takeaways that apply to any app

- Answer from the **signed release** and the production backend, not from source code or memory.
- An unmonetized embedded video can still show ads.
- "Ephemeral" processing is only true if nothing is logged at any hop. Check proxy and server logs.
- Verify that public URLs *work* (forms submit, links resolve anonymously), not just that they load.
- Keep reviewer credentials out of shared docs. Record only the navigation steps and who manages the account.
