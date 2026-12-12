# Nutribench Android Privacy Policy

Last updated: December 12, 2026

This policy describes the Nutribench Android app and the shared services it uses for meal logging, nutrition estimates, optional Health Connect integration, and email-based history recovery. Contact the Nutribench team at **eleg-nutribench@ucsb.edu** with questions or privacy requests.

## Account and meal information

You can use Nutribench without providing an email address. The app creates an account identifier and an installation identifier to associate your records with your account. Optional email verification processes your email address, verification state and authentication information so you can restore synced history. These records are linked to your account; they are not anonymous data.

Our servers store meal descriptions, dates and times, nutrition estimates and explanations, edits, uploaded food photos, enabled goals, and goal/streak information. Service providers process technical information needed to operate and secure their services. Android does not currently register for push notifications or include an AI chat feature. Existing information from older clients can remain associated with the same shared account.

## Health Connect

With your permission, Nutribench reads supported blood glucose, nutrition, steps, active calories, exercise sessions and heart rate from Health Connect. It uses these records for charts, daily summaries, meal-history comparisons and goal progress. Historical access is requested only when supported, so you can view earlier records. Availability depends on your permissions and other apps supplying data to Health Connect.

Two separate Settings controls start off:

- **Save meal nutrition to Health Connect:** with write permission, Nutribench writes estimated carbohydrates, protein, fat and calories for meals you log or edit on this Android installation. Edits and deletions update matching Nutribench entries. A local queue retries interrupted writes. Restoring history does not automatically write every previous meal to Health Connect. Turning the option off stops further updates; existing Health Connect records remain.
- **Back up health data:** after an in-app disclosure and your confirmation, Nutribench uploads readable glucose and carbohydrate/protein/fat records to its servers under your account. Backups contain values, units, timestamps, record/revision identifiers and source-app information. Uploads occur during foreground refresh. Successfully uploaded records can be displayed after account recovery. Changes and deletions are reconciled for periods the app can fully read; minimal identifiers may be retained to prevent deleted records being uploaded again. Turning backup off stops new uploads and does not erase existing backups.

This Android client does not upload the steps, active-calorie, exercise or heart-rate daily totals it reads locally. Your selected goals and goal awards are synced. Health Connect does not supply insulin-delivery records to this client; available insulin history comes from your existing Nutribench cloud backups, including those uploaded by iOS. Restored health records are displayed within Nutribench and are not automatically written into Health Connect. Nutribench never writes estimated glucose or insulin.

Health access is optional. You can revoke individual permissions in Health Connect; this stops future access but does not erase data already uploaded. Charts and health-based goals depend on available data and permissions. Original health records remain managed by Health Connect and their source apps.

## Nutrition estimates and service providers

Meal descriptions are sent through our backend to OpenAI to generate nutrition estimates. Photos you select are uploaded for your meal diary; the current Android nutrition-estimation request uses your typed description. Estimates may be inaccurate and are informational, not medical advice or insulin-dosing recommendations.

Nutribench uses Amazon Web Services for backend processing and photo storage, MongoDB Atlas for application records, Supabase for authentication, Google Workspace for verification-email delivery, and OpenAI for nutrition estimation. Providers process information needed for these services under their applicable service arrangements and policies. Google provides Health Connect and Android system services. Processing may take place outside your country, including in the United States.

We use information to provide logging, synchronization, charts, goal tracking, account recovery and support. Authorized operators can access records when needed to operate the service or respond to a support request. The Android app has no advertising or cross-app advertising-tracking features. Health data is used for the app's health features, not targeted advertising.

## Storage and retention

Nutribench keeps encrypted account credentials and caches in app-private storage on your device and stores synced information on its servers. Supported service requests use encrypted network connections. No storage or transmission method provides an absolute security guarantee.

**Uploaded meal photos currently use URLs that can be opened by anyone who has the URL.** Account verification does not restrict access to these URLs. Avoid uploading sensitive documents or information you do not want accessible through a shared link.

Synced records do not automatically expire when you uninstall the app or after one week. Email verification helps recover successfully synced information after reinstalling or changing devices; it cannot recover data that never uploaded. Guest history may become inaccessible if you lose the installation before verifying an email. Android device auto-backup is disabled for app account data to avoid restoring encrypted data without its device key.

## Your choices and account deletion

You may decline optional email verification, choose which photos to attach, revoke Health Connect permissions, and turn off health writing or backup. You can edit or delete individual meals using the app. Deleting a meal does not by itself guarantee removal of its photo from storage.

**To request deletion of your account and associated information, use [Delete your Nutribench account and data](account-deletion.md), or email eleg-nutribench@ucsb.edu with the subject “Nutribench account deletion.”** The same page is linked from Settings → Request account deletion. You do not need to reinstall the app to request deletion. Account deletion affects the shared account across iOS and Android.

We may verify ownership before acting on access, correction or deletion requests. Never send a password, one-time verification code or authentication token to support. Removal from active systems may not immediately remove service-provider backups or operational logs; applicable retention rules and legal obligations also affect those copies. Support will explain relevant exceptions and expected timing when processing your request.

## External links and updates

The app can open a demonstration video, policy or support resource in your browser. External websites have their own privacy practices. This policy may change with the app and its services; the date above identifies this revision.
