# SMART Patient App

A static, patient-facing SMART on FHIR R4 app for viewing a sandbox patient’s recent history and sharing a summary through a SMART Health Link.

- [Open the deployed app](https://crknight1.github.io/Smart-FHIR-App/)
- [Start patient sign-in](https://crknight1.github.io/Smart-FHIR-App/launch.html)
- [Source repository](https://github.com/Crknight1/Smart-FHIR-App)

## Launch instructions

1. Open the [app home page](https://crknight1.github.io/Smart-FHIR-App/).
2. Select **Sign in**. The app starts a **standalone patient launch** against the SMART Health IT R4 sandbox.
3. On the sandbox’s patient login page, select a synthetic patient and select **Login**. The demo login accepts any password if the page asks for one.
4. The browser returns to `index.html`. Confirm that the patient’s name and demographics appear, followed by **Recent History** and the **Visual Timeline**. Available records depend on the selected patient.
5. Use the timeline’s resource and date filters to explore the history. Select **Create SMART Health Link** at the bottom to generate a link and QR code when the browser supports the required features.
6. Select **Sign out** to return to the home page. To see a different patient, sign in again and choose another sandbox patient.

The default launch uses the settings in `launch.html` and requires no client secret or manual configuration. The health check is available at [health.html](https://crknight1.github.io/Smart-FHIR-App/health.html).

## Requirement 1: Working app and clear purpose

The app is for patients who want to review a readable history and share a portable summary. It shows demographics, recent measurements, a right hip replacement when recorded, conditions, immunizations, and allergies or intolerances. The timeline places dated records in resource lanes and shows active conditions as bars through today when no end is recorded.

The app extends the starter flow with a patient record layout, coded result formatting, a date and resource filterable timeline, and an in-browser summary sharing workflow.

## Requirement 2: FHIR data retrieval and use

After authorization, `index.html` calls `client.patient.read()` and uses `client.patient.id` in patient-scoped searches.

| Resource | Request and use |
| --- | --- |
| Patient | `client.patient.read()` supplies the name, gender, birth date, age calculation, and MRN when available. |
| Observation | `searchObservations()` requests LOINC 8302-2, 85354-9, 8480-6, 8462-4, 2085-9, and 13457-7 for height, blood pressure, HDL, and LDL. It reads quantities and blood pressure components. |
| Procedure | `searchHipProcedure()` requests the patient’s procedures and filters for SNOMED CT 443435007, total replacement of the right hip joint. |
| Condition | `searchConditions()` reads the patient’s conditions. The app uses code, clinical status, onset or recorded date, and abatement fields. |
| Immunization | `searchAdditional()` reads the patient’s immunizations and displays vaccine names, status, and administration dates when available. |
| AllergyIntolerance | `searchAdditional()` reads the patient’s allergies and intolerances and displays the coded name, status, and onset or recorded date. |

Condition, Immunization, and AllergyIntolerance searches follow the server’s next-page links. The Observation and Procedure searches currently read the first page, up to the requested count of 100. The summary selects recent values for display. The timeline uses the loaded records and supports resource and date filtering.

## Requirement 3: SMART workflow and settings

| Setting | Current configuration |
| --- | --- |
| Launch type | Standalone patient launch. Open `launch.html`; the sandbox supplies the selected patient context during authorization. |
| FHIR server base URL (`iss`) | `launch.html` constructs an R4 sandbox URL under `https://launch.smarthealthit.org/v/r4/sim/` using its `launchOptions`, followed by `/fhir`. |
| Client ID | `my_web_app` identifies the public demo client. It is distinct from an access token or client secret. |
| Redirect URI | `index.html`, resolved to `https://crknight1.github.io/Smart-FHIR-App/index.html` for this deployment. A registered deployment must use its matching redirect URI. |
| SDK | `fhirclient@3.0.1`, loaded from jsDelivr in both HTML pages. |

The requested scope string in `launch.html` is

```text
launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/Procedure.read
```

- `launch/patient` requests patient context for the standalone launch.
- `openid` and `fhirUser` request identity information.
- The patient read scopes request access to the named resource types. The current page does not read MedicationRequest, although that scope remains in the launch configuration.
- The authorization server determines the granted scopes, which can differ from the requested scopes.

In `launch.html`, `FHIR.oauth2.authorize()` starts authorization and redirects the browser to the sandbox. The SDK uses the server’s SMART configuration to manage the authorization flow. After the patient signs in, the browser returns to `index.html` with an authorization code. `FHIR.oauth2.ready()` handles the return and code-to-token exchange as needed, then supplies the authorized client. The page reads the patient and makes the patient-scoped FHIR requests above. The app does not implement its own token exchange.

## Requirement 4: Accurate and understandable information

Recent History uses readable labels, units, dates, and up to two decimal places for measurements. Repeated coded conditions, immunizations, and allergies are reduced to the newest entry for display. The timeline retains loaded entries, and active conditions without a recorded end extend through today. A condition without a usable date can appear in history without a timeline marker.

Missing values do not establish that a patient has no allergies or conditions. The page hides empty result rows, shows an empty message when appropriate, and displays text when a request fails. A missing or unsupported SNOMED terminology response can leave an unclassified condition as a marker. The app is a sandbox display and does not provide medical advice or a complete clinical record.

## Requirement 5: Responsible development

The demonstration uses synthetic patient data from the SMART Health IT sandbox. Use synthetic records for the recording and submitted materials. The repository contains public demo settings and no client secret or password. The SDK handles the authorization response and access token in the browser. Keep tokens, passwords, and generated patient links out of screenshots, recordings, and commits.

The app is read-only with respect to patient FHIR resources. It depends on the sandbox, the browser’s Web Crypto and compression support, and external library delivery. It does not validate the generated document against the full IPS profile. Its date and resource coverage depends on the server response and available permissions.

## Requirement 6: Kill the Clipboard

The patient can select **Create SMART Health Link** to build an IPS-style FHIR document from the loaded patient, results, procedures, conditions, immunizations, and allergies. The browser compresses and encrypts the document, then embeds it in a SMART Health Link. The page displays a copyable viewer link and attempts to render a QR code. The viewer link points to `viewer.tcpdev.org` and carries the SHL in its URL fragment. The app does not upload the IPS to a hosting service.

A recipient can open the link or scan the QR code with a compatible viewer to access the summary. This can reduce repeated intake entry by giving the recipient the patient’s existing information. The link contains the key needed to read the embedded data, so anyone with the link can access it. Share only with the intended recipient. Large summaries can produce dense or oversized QR codes. The copyable link remains available if QR rendering fails. Viewer compatibility and scanning depend on the receiving app and device.

## Recording and submission checklist

- Record the screen and microphone with OBS Studio. Aim for 6–8 minutes and keep the entire recording at or below 10:00.
- Demonstrate the working app and explain requirements 1–5. Show the actual launch and data retrieval code, including the authorization-code and access-token exchange.
- Demonstrate requirement 6 in the same recording. Show what a recipient can open with the link or QR code and explain how it reduces repeated entry.
- Upload the recording to YouTube, watch it, and confirm reviewers can open it without requesting access.
- Submit the deployed app link, repository link, README in the repository, and the YouTube link. Add the recording link here after uploading it.

## Project files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the SMART standalone authorization flow. |
| `index.html` | Handles the authorization return, displays the record and timeline, and creates the link. |
| `health.html` | Static hosting check. |
| `.nojekyll` | Tells GitHub Pages to serve the static files as-is. |
