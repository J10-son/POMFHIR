# My Medication Record

A patient-facing SMART on FHIR app that helps patients review prescriptions and documented allergies, record discrepancies and questions, and share a medication-focused record with healthcare professionals to support medication reconciliation. It runs as static files on GitHub Pages against the SMART Health IT FHIR R4 sandbox. Use synthetic demo data only.

- **App:** https://j10-son.github.io/POMFHIR/launch.html
- **Repository:** https://github.com/J10-son/POMFHIR

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | https://j10-son.github.io/POMFHIR/launch.html |
| Sandbox | SMART Health IT R4 sandbox (launch.smarthealthit.org). The settings are already in `launch.html`. |
| Launch mode | Patient standalone launch (sandbox launch type 3). |
| Settings to enter | None. The public client ID, issuer, redirect and scopes are configured in the app. |

1. Open the first URL. The page displays “Starting patient sign-in…” and redirects to the sandbox.
2. On Patient Login, select a synthetic patient and sign in. Review and approve the requested permissions if prompted.
3. The browser returns to `index.html`. Success looks like the **My Medication Record** page with Patient information, My prescribed medications, My allergies, Additional medications and notes, and Share my medication record.
4. Enter a fictional medication note under a prescription. In My allergies, enter a fictional substance and reaction, then select Add allergy. Try Edit or Remove.
5. Enter a fictional over-the-counter medication or question in Additional medications and notes.
6. Select **Create QR code and link**. Open the generated link or scan the QR code on another device. The built-in recipient view opens without SMART sign-in. Confirm that original prescriptions, documented allergies, patient medication notes, reported allergies and additional notes appear.
7. Select Sign out to end the local SMART session. Reloading or signing out discards unshared notes and edits.

The [health check](https://j10-son.github.io/POMFHIR/health.html) confirms static hosting. Start again from the hosted launch URL if sign-in fails.

## Requirement 1: Working app and clear purpose

**Who it is for:** patients preparing for a healthcare visit, hospital admission, or medication reconciliation.

**Problem:** the prescriptions and allergies recorded by a healthcare organization may differ from what a patient actually takes or experiences. Patients may have difficulty identifying discrepancies and communicating them to their care team.

The app allows a patient to:

- Review their name and date of birth, prescribed medications, directions, prescription dates and statuses.
- Add a personal note under each prescription, such as a concern about side effects, a difference in use or a question.
- Review documented allergies and reactions and add, edit or remove their own allergy reports.
- Record additional medications, vitamins, supplements and questions.
- Share the current medication review with a healthcare professional using an encrypted SMART Health Link and QR code.

The patient reviews and supplements the record. Formal medication reconciliation remains the responsibility of the healthcare team.

**Changes from the starter app:** The starter application displayed a general patient summary with conditions, immunizations, observations, allergies, and medications. This version retains the SMART patient standalone authorization workflow, narrows FHIR retrieval to patient demographics, medications, and allergies, and adds patient-entered medication notes and allergy reports. The original summary is replaced with a medication-focused FHIR document that incorporates newly constructed MedicationStatement and AllergyIntolerance resources alongside existing healthcare information. The redesigned interface uses mobile-friendly cards and includes a built-in recipient viewer that retrieves, decrypts, and displays the shared document, including patient-reported information.

## Requirement 2: FHIR data retrieval and use

The SMART Health IT R4 sandbox issuer is `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. Clinical retrieval requests use HTTP GET through the authorized FHIR client. Shared documents are retrieved using the SMART Health Link manifest workflow described in Requirement 6.

| FHIR resource | Request | Used for |
| --- | --- | --- |
| Patient | `Patient/{id}` via `client.patient.read()` | Patient name and birth date. |
| MedicationRequest | `MedicationRequest?patient={id}&_include=MedicationRequest:medication` | Prescribed medications, directions, status and authored date. |
| Medication | Included in the MedicationRequest search when supported | Resolves medication names referenced by prescriptions. Contained resources and medication reference displays are also supported. |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Documented substances and reaction manifestations. |

`readPrescriptions()` retries with a patient-scoped MedicationRequest search without `_include` if the include request fails. Searches follow all returned pages through FHIR Client JS. The app obtains the patient ID from `client.patient.id`, supplied by the SMART authorization context.

**How the resources relate:** MedicationRequest.subject and AllergyIntolerance.patient point to the selected Patient. MedicationRequest.medicationReference can identify a Medication resource. A prescription may instead carry its own medicationCodeableConcept. `loadRecord()`, `readResources()`, `readPrescriptions()` and `linkedMedication()` retrieve and connect these records.

When a patient shares their review, the browser builds a FHIR R4 document Bundle containing a Composition, Patient, original MedicationRequest and AllergyIntolerance resources, included Medication resources, and patient-entered information. Patient notes are represented by MedicationStatement resources with status `unknown`, the patient as information source, and `derivedFrom` linking the note to the original prescription. Additional allergies are represented by AllergyIntolerance resources with the patient as asserter and verification status `unconfirmed`. General notes appear in a Composition narrative section.

`buildDocument()` and `rewriteReferences()` create document-local UUID references for included resources. References to related resources outside the document remain external. The assembled document is medication-focused and has no claim of IPS profile conformance.

## Requirement 3: SMART workflow and settings

Library: FHIR Client JS 3.0.1, loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | Patient standalone, initiated by opening `launch.html`. The sandbox launch type is 3. The `launch/patient` scope requests a selected patient context. |
| FHIR server base URL (iss) | `sandboxIss` is built from the SMART Health IT R4 sandbox URL and encoded `launchOptions`. The library uses issuer-specific SMART metadata to discover authorization and token endpoints. |
| Client ID | `my_web_app` identifies the public demo client. The application has no client secret. PKCE protects the authorization code exchange. |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/MedicationRequest.read patient/AllergyIntolerance.read`. |
| Redirect URI | `index.html`, resolved to the hosted app URL `https://j10-son.github.io/POMFHIR/index.html`. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library handles discovery, state, PKCE and redirection to the sandbox sign-in. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`. The library validates the callback state, exchanges the code and PKCE verifier for a token, and returns an authorized client. |
| Accessing FHIR | `client.patient.id` identifies the selected patient. The library attaches the bearer access token to authenticated FHIR requests. |

The `openid` and `fhirUser` scopes request identity information. The patient read scopes limit the requested clinical access to the selected patient's demographics, prescriptions and allergies. The app removed Condition, Observation and Immunization permissions when its purpose changed. Access to referenced Medication resources through an include is dependent on server policy. The server can grant fewer scopes than requested.

The application defines the configuration, invokes the library, uses returned patient context, and renders the FHIR data. The library implements the OAuth 2.0/SMART protocol mechanics. A QR recipient enters the hosted app through the SMART Health Link URL fragment. Recipient mode retrieves the encrypted snapshot without starting OAuth or requesting clinical records.

## Requirement 4: Accurate and understandable information

- The page uses patient-facing labels such as My prescribed medications and My allergies.
- Medication names, directions, statuses and dates preserve the recorded information. Missing names or demographics have text fallbacks.
- Loading, missing data and retrieval errors are communicated with text. Empty documented allergy and prescription lists indicate that records were not returned.
- Provider-documented information is read-only. Personal notes and newly reported allergies are visibly separated from those records.
- Free-text annotations are preserved as written. The app does not infer dosing changes, adherence or clinical advice from them.
- New allergy reports are explicitly unconfirmed in the shared document. A patient can revise or remove their own reports before sharing.
- The recipient view displays each Composition narrative section, including patient medication notes, unconfirmed allergy reports, and general notes. Multiline notes retain their line breaks and user text is displayed safely.
- Sharing is disabled if either clinical section fails to load. A shared document represents the information present when the share button is clicked.

## Requirement 5: Responsible development

- **Synthetic data only:** the app is designed for the SMART Health IT demonstration sandbox. Enter fictional notes and allergy reports.
- **Least privilege:** the application requests patient-specific read scopes and performs only read requests against the FHIR server. It never creates, updates or deletes originating clinical records.
- **Credentials:** the public client has no embedded password or client secret. FHIR Client JS manages temporary OAuth state and tokens in browser session storage. Sign out clears that storage. Tokens are not included in the shared document.
- **Patient-entered information:** notes and allergy drafts are maintained in memory during the page session. No database or persistent application storage is used.
- **Sharing:** JOSE encrypts the document locally using A256GCM and a randomly generated key. The public demo host receives ciphertext. The decryption key is carried in the SMART Health Link URL fragment, and the recipient decrypts the file locally. The share URL excludes OAuth callback parameters.
- **Limitations:** anyone who has the link or QR code can access the shared copy. The prior QR code opened successfully in the user's live test. The updated recipient view still requires live verification. Demo host retention and access controls are unverified. The app does not implement a passcode, expiry or revocation facility. The shared document includes references to some related resources outside the bundle. It is designed to support a discussion with the care team.

## Requirement 6: "Kill the Clipboard" feature

This requirement applies because the application is patient-facing.

Patients can electronically retrieve their prescriptions and documented allergies, add missing information and discrepancies once, and share the resulting medication review with their care team. The recipient can open the QR code or link on another device, reducing paper re-entry and manual transcription. The QR opens a read-only recipient view with clearly labeled clinical and patient-reported sections.

`shareRecord()` captures the latest patient notes. `buildDocument()` assembles the medication-focused FHIR document. `createHealthLink()` encrypts it and uploads the encrypted file to the public SMART Health Link demo server. `drawQr()` generates a QR code containing the hosted `index.html` URL and its SMART Health Link fragment.

`openSharedRecord()` decodes the link, requests the HTTPS manifest, retrieves the encrypted file, and uses JOSE to decrypt and authenticate it locally. `renderSharedDocument()` displays patient identity and every Composition narrative section, including original prescriptions, documented allergies, individual medication notes, additional allergies and general notes. The provider views this snapshot without the patient’s access token or a provider SMART sign-in. Changes after sharing require a newly generated QR code.

The shared document includes the original prescriptions and allergies, patient-reported medication notes, additional allergy reports and general notes.

The feature is intended to support medication reconciliation by making patient-supplied information available for review. Receiver-side import into an EHR is outside the implemented workflow.

## SMART authorization and sharing diagram

```mermaid
sequenceDiagram
    actor Patient
    participant App as GitHub Pages app
    participant Auth as SMART authorization server
    participant FHIR as FHIR R4 sandbox
    participant Host as Encrypted demo host
    actor Provider
    participant Viewer as Built-in recipient view
    Patient->>App: Open launch.html
    App->>Auth: Authorize with scopes, state and PKCE challenge
    Patient->>Auth: Select patient, sign in and approve
    Auth-->>App: Redirect to index.html with code and state
    App->>Auth: Exchange code with PKCE verifier
    Auth-->>App: Access token and patient context
    App->>FHIR: Read Patient, MedicationRequest and AllergyIntolerance
    FHIR-->>App: Patient-scoped FHIR resources
    Patient->>App: Add personal notes and allergy reports
    App->>App: Assemble and encrypt FHIR document
    App->>Host: Upload encrypted file
    App-->>Patient: SMART Health Link and QR code
    Patient-->>Provider: Share QR code
    Provider->>Viewer: Open shared QR link
    Viewer->>Host: POST manifest request
    Host-->>Viewer: Encrypted file or file location
    Viewer->>Viewer: Decrypt locally and render document sections
    Viewer-->>Provider: Display prescriptions, allergies and patient notes
```

## Testing and known limitations

| Area | Verification |
| --- | --- |
| Application code | Local synthetic tests passed for medication and allergy retrieval, patient notes, allergy add/edit/remove and document generation. |
| FHIR document | Local tests checked internal references and separation of original and patient-reported data. A full FHIR validator run remains outstanding. |
| Encryption and QR | Local AES-GCM round-trip and mocked upload/QR checks passed. The previous QR code opened in the user's live test. |
| Updated recipient view | Local synthetic tests passed for the new QR destination, embedded and downloaded manifest files, decryption, display of medication notes, patient allergies and multiline general notes, and opening without SMART OAuth. Live verification of the updated viewer remains outstanding. |
| End-to-end demonstration | Sign in with a synthetic patient, enter fictional notes and allergies, generate a new QR code and scan it on another device. Confirm patient identity and all five clinical and patient-reported sections appear. |

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient standalone SMART sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | OAuth redirect target, medication review interface, resource retrieval, document assembly, encryption, QR sharing and the built-in read-only recipient view. |
| `health.html` | Static hosting health check. |
| `.nojekyll` | Serves static files on GitHub Pages. |
| `README.md` | Launch instructions and six credentialing requirements. |

## Publishing your own copy

1. Fork the repository, retaining all root files, including `.nojekyll`.
2. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, and save.
3. Once deployed, visit `https://<owner>.github.io/<repo>/launch.html`. Start sign-in from the hosted page so the callback returns to an HTTPS URL.

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [FHIR R4 MedicationRequest](https://hl7.org/fhir/R4/medicationrequest.html)
- [FHIR R4 MedicationStatement](https://hl7.org/fhir/R4/medicationstatement.html)
- [FHIR R4 AllergyIntolerance](https://hl7.org/fhir/R4/allergyintolerance.html)
- [FHIR R4 documents](https://hl7.org/fhir/R4/documents.html)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [FHIR Client JS](https://docs.smarthealthit.org/client-js/)
