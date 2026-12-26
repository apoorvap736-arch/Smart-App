# SMART Patient App

A patient-facing SMART on FHIR demo that retrieves a patient's record from the SMART Health IT R4 sandbox, displays a searchable International Patient Summary (IPS), and lets the patient prepare a selected-record SMART Health Link (SHL).

## Launch instructions

1. Open the patient sign-in page: <https://apoorvap736-arch.github.io/Smart-App/launch.html>.
2. The app uses the SMART Health IT R4 sandbox at <https://launch.smarthealthit.org/>. This is a standalone patient launch; no EHR launch or separate launcher setup is required.
3. Use a synthetic sandbox patient when prompted. The sandbox supplies the FHIR server and patient launch context. No user-supplied client secret or access token is required.
4. Approve/sign in to the sandbox. It redirects to the app's `index.html` URL.
5. A successful launch shows the patient identity and any available Problems, Allergies, Medications, Immunizations, and Results records. Sections may be empty or unavailable; see Requirement 4.

An optional patient-picker page is available at `launch/launch.html`; it lets you select a sample patient before starting the same SMART authorization flow. For the simplest reviewer path, use `launch.html`.

The deployed URL above returned HTTP 200 when checked on December 10, 2026. Its served file timestamp predates the current local app edits. Before submitting, publish the repository version shown in the recording, then repeat the launch steps from the deployed URL and confirm that it displays the current version.

## Requirement 1: Working app and clear purpose

The app is for patients who want a readable, consolidated view of their health information and a way to select information for sharing. It displays the signed-in patient's available records in separate sections, with search, category filtering, and sorting. The patient can select records for an IPS document and create a QR code and link for a compatible SHL viewer.

Beyond a basic starter sign-in/launch flow, this version adds the patient summary, record search/filter/sort, per-record sharing selection, IPS document assembly, client-side encryption, SHL link creation, and QR display. It does not write or change records in the source FHIR server.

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

GitHub Pages is configured to serve the repository root from `main`. After publishing changes, verify that the deployed app matches the repository version used in the recording. The YouTube demonstration link should be added here after uploading and checking that it is viewable without requesting permission.
