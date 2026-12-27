# SMART Patient App

A patient-facing SMART on FHIR demo that retrieves a patient's record from the SMART Health IT R4 sandbox, displays a searchable International Patient Summary (IPS), and lets the patient prepare a selected-record SMART Health Link (SHL).

## Launch instructions

1. Open the patient sign-in page: <https://apoorvap736-arch.github.io/Smart-App/launch.html>.
2. The app uses the SMART Health IT R4 sandbox at <https://launch.smarthealthit.org/>. This is a standalone patient launch; no EHR launch or separate launcher setup is required.
3. Use a synthetic sandbox patient when prompted. The sandbox supplies the FHIR server and patient launch context. No user-supplied client secret or access token is required.
4. Approve/sign in to the sandbox. It redirects to the app's `index.html` URL.
5. A successful launch shows the patient identity and any available Problems, Allergies, Medications, Immunizations, and Results records. Sections may be empty or unavailable; see Requirement 4.

An optional patient-picker page is available at `launch/launch.html`; it lets you select a sample patient before starting the same SMART authorization flow. For the simplest reviewer path, use `launch.html`. The picker redirects to `../index.html`, the app page at the repository root.

Before submitting, publish the repository version shown in the recording, then repeat the launch steps from the deployed URL and confirm that it displays the current version. An HTTP success response alone does not confirm that SMART authorization or FHIR data retrieval works.

## Requirement 1: Working app and clear purpose

The app is for patients who want a readable, consolidated view of their health information and a way to select information for sharing. It displays the signed-in patient's available records in separate sections, with search, category filtering, and sorting. The patient can select records for an IPS document and create a QR code and link for a compatible SHL viewer.

Beyond a basic starter sign-in/launch flow, this version adds the patient summary, record search/filter/sort, per-record sharing selection, IPS document assembly, client-side encryption, SHL link creation, and QR display. It does not write or change records in the source FHIR server.

Observation results show the returned value and result date when present. When one numeric reference range has compatible units, the app adds a range bar with a value marker and a written status.

## Requirement 2: FHIR data retrieval and use

- **Sandbox:** SMART Health IT R4 at `https://launch.smarthealthit.org/`.
- **Patient:** `index.html` gets the patient context from the SMART client and calls `client.patient.read()` to retrieve the matching `Patient`.
- **Clinical resources:** The app searches `Condition`, `AllergyIntolerance`, `MedicationRequest`, `Immunization`, and `Observation` for the signed-in patient. It requests each resource type with `patient=<patient id>&_count=100` and follows FHIR Bundle `next` links.
- **Processing:** Every returned resource must have the expected resource type and a `patient` or `subject` reference to the signed-in patient's ID. Search results are deduplicated and grouped into the matching screen section. The IPS builder uses the same patient and selected clinical resources.

The resources relate to the `Patient` through their FHIR patient/subject references. The app checks those references rather than treating a resource returned by a broad search as belonging to the active patient. The app does not request `Procedure` or `MedicationStatement` with its current scopes.

Relevant implementation: `loadSummary()`, `searchAll()`, `belongsToPatient()`, and `ipsBundle()` in `index.html`.

## Requirement 3: SMART workflow and settings

- **Launch type:** Standalone patient launch. Open `launch.html`; the SMART Health IT sandbox supplies the server and patient context during sign-in. `launch/launch.html` is an optional sample-patient picker that then starts the same standalone flow.
- **FHIR base URL (`iss`):** `launch.html` constructs a SMART Health IT R4 simulator URL and passes it as `iss`. The SMART client library uses the FHIR server's SMART configuration to discover the authorization and token endpoints.
- **Client ID:** `my_web_app` identifies this public browser app to the sandbox. It is not a client secret and is not an access token; the app does not embed a client secret.
- **Scopes:** `launch/patient` requests patient launch context; `openid` and `fhirUser` request the user's identity context; `patient/Patient.read` permits reading the patient; and the resource-specific `.read` scopes permit reading the five clinical resource types listed in Requirement 2. A server may grant fewer scopes than requested. The app reports resource retrieval failures and does not treat an authorization failure as an empty record.
- **Redirect URI:** `redirectUri: "index.html"` sends the browser back to the app's `index.html` after authorization. The resolved URL must be accepted by the SMART server's client configuration and match the deployed app location.
- **Starting authorization:** `FHIR.oauth2.authorize({...})` in `launch.html` sends the browser to the authorization server. The library handles the SMART authorization-code flow and the redirect; the app does not handle credentials by hand.
- **Completing authorization:** On return, `FHIR.oauth2.ready()` in `index.html` processes the authorization response, obtains/prepares the access token through the client library as needed, and returns an authorized client. The app uses that client for `client.patient.read()` and authorized FHIR searches. The patient context from SMART determines which patient's resources are searched.

The library is loaded from `fhirclient` 3.0.1 in the HTML pages. The authorization setup is in `launch.html`; callback handling and authorized requests are in `index.html`.

## Requirement 4: Accurate and understandable information

Missing name, gender, birth date, and age are labelled as not recorded. An empty resource search is described as no matching records returned; a failed/forbidden resource request is separately shown as unavailable or denied. The app does not translate an unavailable allergy search into “no known allergies.” If SMART authorization fails for a resource, health-link creation is disabled until the patient signs in again.

The summary only presents the fields the current UI formats from the returned FHIR resources. It is not a complete longitudinal record, clinical interpretation, or substitute for professional care. The data depends on what the sandbox returns and what the granted scopes permit. The generated IPS marks empty sections with an explanatory reason.

Range bars are informational, not clinical interpretation. The app only plots a single numeric range when the result and both bounds are numeric and their unit metadata matches. It does not guess among multiple ranges or automatically apply age-/patient-specific ranges; ambiguous or missing ranges are explained in text. The value, lower and upper bounds, and a written comparison status remain visible so meaning does not depend on color.

## Requirement 5: Responsible development

- **Synthetic data:** Demonstrate with synthetic patients from the SMART Health IT sandbox, not real patient information.
- **Secret protection:** The app uses a public client ID and does not include a client secret. Do not publish, record, or submit access tokens, passwords, or real health information. The SMART client handles authorization state in the browser; never copy token-bearing URLs or browser storage into public materials.
- **Limitations:** This is a demonstration, not a production medical service. It reads data but does not update the source record. Its resource coverage is limited to the scopes above. Health-link hosting and viewing depend on external services. The repository has not verified the complete live upload, manifest, and viewer-decryption path; use sample data only and do not rely on the sharing feature for real care.

## Requirement 6: “Kill the Clipboard” feature

**Applicable.** The app is patient-facing and includes an IPS/SHL sharing workflow. It assembles the patient and selected resources into an IPS document, encrypts the document in the browser with a random AES-256-GCM key, uploads the encrypted file to the external SHL demo service, and displays a QR code/link for a compatible viewer. The patient can select or deselect records before creating the link, reducing the need to manually re-enter the selected information.

The code expects `POST https://api.vaxx.link/api/shl` to return a link ID and management token, then sends the encrypted file to `POST /api/shl/{id}/file`. The management token is used for the upload and is not placed in the sharing URL. If link creation times out before the app receives an ID, the app disables retry because the external service may already have created a link. The sharing path depends on `api.vaxx.link` and `viewer.tcpdev.org`; end-to-end upload, manifest retrieval, and compatible viewer decryption have not been verified. The decryption key is part of the full sharing link, so anyone who obtains that link may be able to access the information. Demonstrate with synthetic data only. Do not claim production-ready or verified sharing.

## Repository and publication

- Source repository: <https://github.com/apoorvap736-arch/Smart-App>
- GitHub Pages app entry point: <https://apoorvap736-arch.github.io/Smart-App/launch.html>
- Health check: <https://apoorvap736-arch.github.io/Smart-App/health.html>

GitHub Pages is configured to serve the repository root from `main`. After publishing changes, verify that the deployed app matches the repository version used in the recording.

## Recording and YouTube submission

The YouTube demonstration link is **pending recording and upload**. Do not submit until the deployed app matches this repository version, the recording is watched back, and the video is accessible without requesting permission.

### Record with OBS Studio

1. Publish the final repository version to the `main` branch and wait for GitHub Pages to finish deploying. Open `https://apoorvap736-arch.github.io/Smart-App/launch.html` in a private/incognito browser window and confirm that the current sign-in page loads.
2. Use only a synthetic SMART Health IT patient. Close unrelated tabs and apps, turn off notifications, and make sure no real patient information, passwords, access tokens, or token-bearing URLs can appear in the recording. Do not copy tokens or browser storage into the video.
3. Open OBS Studio. In **Settings → Video**, choose a readable canvas/output size such as 1920×1080 at 30 FPS. In **Settings → Output → Recording**, choose a local recording folder, a common format such as MKV, and a quality setting that keeps text readable. Use **Settings → Audio** to select the microphone you will narrate into.
4. In the **Sources** panel, add a **Window Capture** for the browser (or a **Display Capture** if Window Capture does not show the browser correctly). Add the microphone as an audio input if it is not already active. Preview the scene: app text and code should be legible, and the microphone meter should move when you speak.
5. Make a short test recording. Play it back and check that screen capture, narration, and volume are clear. Adjust the browser zoom and OBS source size as needed. Crop out the browser address bar or pause recording during the authorization redirect so no authorization code or token-bearing URL is captured.
6. Prepare the demo tabs in this order: (a) the deployed `launch.html` sign-in URL; (b) the SMART sandbox login; (c) the returned app page, `index.html`; (d) `launch.html` source in VS Code; (e) `index.html` source in VS Code; and (f) the README/repository. Sign in with a synthetic patient, then leave the returned `index.html` tab open while showing the source. `launch.html` starts SMART authorization and redirects back to `index.html`; do not open `index.html` directly as a substitute for signing in. The narration script below follows this order. Rehearse once, then record in one take aiming for about 6:00; the entire final video must be under 10:00.
7. In OBS, click **Start Recording**, perform the walkthrough, then click **Stop Recording**. If OBS produced MKV, use **File → Remux Recordings** to create an MP4. Watch the complete exported file and confirm the duration is 6–8 minutes (never over 10:00), the audio is intelligible, the code is readable, and no secret or sensitive data is visible.

### Upload and submit

1. Sign in to YouTube and choose **Create → Upload videos**. Select the reviewed MP4 and enter a descriptive title, for example **SMART Patient App — Fall 2026 Credential Demonstration**.
2. Set visibility to **Unlisted** if reviewers should access it by link without making it publicly searchable, or **Public** if public access is intended. Do not choose **Private**. Complete the audience setting and other required upload fields.
3. Wait until processing finishes. Open the video link in a private/incognito window where you are not signed in, and verify that it plays without a permission request. Recheck the whole video and its duration.
4. Add the working YouTube URL below, commit/publish the README update, and verify the link again from the published README. Submit the app URL, repository URL, README/repository, and YouTube URL together.

**YouTube demonstration:** Pending upload.

### Six-minute narration and screen-action script

Use the time ranges as pacing guides. Keep the screen actions visible while narrating; pause briefly when switching pages or code. If a live behavior has not been verified, describe it as unverified rather than claiming success.

**0:00–0:35 — Purpose and intended user**

*[Start at the deployed `launch.html` URL. Begin the synthetic-patient sign-in; keep the browser address bar out of the capture.]*

“This is a patient-facing SMART on FHIR app for people who want to review their available health information and choose records to share. It connects to the SMART Health IT R4 sandbox, and I’m using a synthetic patient. Beyond a basic sign-in, it adds a searchable record view and an IPS and SMART Health Link preparation workflow. It reads records; it does not change them.”

**0:35–1:20 — Show the working app**

*[Approve the sandbox sign-in, then show the returned `index.html` patient page. Point out an available result bar; briefly use search or the category filter.]*

“After approval, the sandbox returns the browser to `index.html`, where the patient identity and available record categories appear. Results show the returned value, unit, and date when present. A bar marks the value against one compatible numeric reference range, with a written below, within, or above status. Search and filters help find records. The displayed records depend on the synthetic patient.”

**1:20–2:05 — FHIR requests and use**

*[In `index.html`, show `clinicalResources`, `loadSummary()`, `searchAll()`, and `renderReferenceRange()` for the results bar.]*

“The authorized client supplies the patient context. `client.patient.read()` retrieves that Patient. The app searches Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation using the signed-in patient ID and follows FHIR Bundle next links. Before display, each resource is checked for its type and patient or subject reference. The result bar uses the Observation value and source range; selected resources can also go into the IPS document. Failed requests are shown as unavailable, not as empty results.”

**2:05–3:25 — SMART settings and authorization**

*[Switch to VS Code. Show `launch.html` configuration, then `FHIR.oauth2.ready()` in `index.html`. Do not show the browser address bar, tokens, or browser storage.]*

“This is a standalone patient launch. `launch.html` supplies the SMART Health IT R4 simulator base URL as `iss`. The client library discovers the authorization and token endpoints from the server’s SMART configuration. The public client ID, `my_web_app`, identifies the app; it is not a client secret or an access token.”

“The scopes are `launch/patient` for patient context; `openid` and `fhirUser` for identity; and `patient/Patient.read` for the Patient. The resource scopes are `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, and `patient/Observation.read`; each permits reading that type for this patient. The sandbox may grant fewer scopes than requested.”

“The redirect URI is `index.html`, which must resolve to the registered app location. `FHIR.oauth2.authorize()` starts the authorization-code flow and sends the browser to the authorization server. After approval, the server returns an authorization code to the redirect. `FHIR.oauth2.ready()` handles that callback, and the library exchanges the code at the token endpoint for an access token. The authorized client then uses the token to make FHIR requests in the patient context. I’m showing the code, not any credentials.”

**3:25–4:10 — Accurate display and limitations**

*[Show the Results panel and a missing/unavailable section if the selected synthetic patient provides one.]*

“Missing patient details are labelled not recorded. Empty searches say no matching records were returned; failed or denied searches say unavailable. An unavailable allergy search is never presented as ‘no known allergies.’ The bar is informational, not a diagnosis. If ranges are missing, multiple, context-specific, or use incompatible units, the app explains why it cannot plot them. This is only the subset returned by the sandbox, not a complete record or clinical advice.”

**4:10–4:50 — Responsible development**

*[Show the relevant README section or return to the app.]*

“This demo uses synthetic patient data. The browser app has a public client ID and no embedded client secret. Never put access tokens, passwords, or real health information in source code or the recording. The app is read-only and covers only the requested resource types. Sandbox access and external services can limit its behavior. It is not for care decisions.”

**4:50–5:40 — Patient sharing workflow and honest status**

*[Show record selection and the Create Health Link control. If attempting creation, use only synthetic data. Do not expose the generated sharing link in the recording.]*

“Requirement 6 applies because this is a patient-facing app with a selected-record sharing workflow. The app assembles selected records into an IPS document, encrypts it in the browser, and attempts to upload it to an external demo service before generating a SMART Health Link and QR code. Sharing could reduce repeated manual entry. The hosting and compatible-viewer path have not been verified end to end here, so I will not claim a recipient can open or decrypt it. Anyone with the complete link may access its contents. This is for synthetic data only.”

**5:40–6:00 — Close**

*[Show the app and then the repository/README links.]*

“The README contains the launch steps and supporting explanations, and links to the app and source repository. This demonstration covered the app, FHIR requests, SMART authorization, result limitations, and responsible development. Thank you.”
