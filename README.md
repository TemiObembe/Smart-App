# My Health History: a SMART on FHIR patient app

A patient-facing web app that signs in to a SMART on FHIR sandbox and turns the patient's record into one readable health history: a timeline of visits, therapy sessions and lab results, medications, everyday needs (social determinants of health), an emergency summary, and an International Patient Summary the patient can share with a new clinic as a SMART Health Link and QR code.

**App:** https://temiobembe.github.io/Smart-App/launch.html
**Repository:** https://github.com/temiobembe/Smart-App

All data is synthetic. Do not use this app with real patient records.

---

## Launch instructions

**First URL to open:** https://temiobembe.github.io/Smart-App/launch.html

| Setting | Value |
| --- | --- |
| Sandbox | SMART Health IT launcher, FHIR R4: `https://launch.smarthealthit.org` |
| Launch mode | Standalone patient launch (the app starts the launch itself; no EHR) |
| Settings to enter | None. The FHIR server, client ID, scopes and redirect URI are set in `launch.html`. |

Steps:

1. Open https://temiobembe.github.io/Smart-App/launch.html. The page says "Starting patient sign-in…" and sends the browser to the SMART sandbox.
2. On the sandbox login screen, choose any patient from the list and select **Login**.
3. If the sandbox shows a screen asking you to approve the app's access, approve it.
4. The sandbox returns you to `index.html`. You see "Finishing sign-in…", then "Loading your records… 1 of 16" counting up.

**A successful launch shows** the **Timeline**: "Hello, *first name*", "Your health history", a count of records from `launch.smarthealthit.org`, and a list of visits and lab results grouped by month. The bottom bar (or the left sidebar on a computer) opens **Notes**, **Medications**, **Share** and **Profile**. Profile shows the patient's name, gender, birth date and age, their latest height, blood pressure, HDL and LDL, and their primary care provider and insurance, and an **About you** section with demographics and social history. Each visit shows its doctor and location.

Other entry points:

| URL | Use |
| --- | --- |
| `https://temiobembe.github.io/Smart-App/launch/launch.html` | Same sign-in, but opens the SMART patient browser so you can pick any sandbox patient, not only the 10 in the login list. Choose a patient, use the browser's submit button, then continue from step 3. |
| `https://temiobembe.github.io/Smart-App/index.html?demo=1` | Runs the app on built-in fictional data with no sign-in. For a quick look only: it does not use SMART. |
| `https://temiobembe.github.io/Smart-App/health.html` | Hosting check. |

To start over, open **Profile** and select **Sign out**. If you signed in before the permissions changed, sign out and sign in again.

---

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who see several clinicians (a primary care doctor, specialists, a therapist, urgent care) and need to understand and share their own history.

**What problem it addresses:** a patient's history is scattered across visits, and at every new clinic they fill in the same clipboard of medications, allergies and conditions from memory. Patient portals show lists of codes that are hard to read.

**What the user can do:**

- See every visit and lab report in one timeline, search it, and filter by visits, therapy, labs, or urgent and hospital care.
- Open a visit to see its doctor and location (with address), the reason, diagnoses with their codes, procedures, medications prescribed, measurements and the clinician's note, and add private notes of their own.
- Add a visit that is missing from the record (for example a therapist or a clinic with no online records), then edit or delete it. Added visits are labeled "Added by you".
- See every vaccine on the **Vaccines** screen, grouped by vaccine with each dose (date, place, dose number, lot, site), including doses marked not given or reported by the patient, and add vaccines given elsewhere.
- Read every doctor's note in one place on the **Notes** screen, newest first, and search inside them; each note links to its visit.
- See demographics and social history in **About you**: address, phone, preferred language, race, ethnicity, sex assigned at birth, marital status, smoking status, and, where recorded, work, education and household.
- Read lab results against the lab's reference range, with past values for the same test.
- See their primary care provider and insurance from the record, and add or correct them if the record has none or is out of date.
- See current and past medications, grouped by drug, with prescribed, filled and status steps.
- Review everyday needs (housing, food, transportation, utilities, money, social connection) recorded by clinics, and complete a short check-in.
- Share a summary as a SMART Health Link with a QR code, download it as an IPS document or a FHIR Bundle, and print an emergency summary.
- Fill out a **new-patient form** before a visit: it is filled in from the record (allergies, medications, problems, procedures, vaccines, primary care provider, insurance, emergency contact), the patient adds the reason for the visit and any corrections, then prints it or shares it by QR code.
- See **health problems and allergies** in one list: active and past diagnoses with dates and the visit that recorded them, and allergies with their reactions.
- See **lab and vital trends**: a line chart of a test over time with the lab's range shaded, hover details, and a table view.
- Read **care plans and goals**: what each plan asks the patient to do, its status, and progress toward each goal with the latest matching result.
- See **procedures and imaging** (surgeries, tests and scans) and **upcoming appointments**, and add an appointment to their own calendar.
- Answer **"Still taking this?"** for prescriptions still marked active with no prescription or fill in six months. The answer is saved on the device and used in the new-patient form and shared summaries.
- Use the app in **English or Spanish**.

**What was added beyond the starter app.** The course starter signed in and showed the Patient's identity (commit `e7af5e1`); a later starter update added a basic IPS list and a SMART Health Link (commits `4916dc7` to `64aa17a`). This version adds:

| Area | Starter | This app |
| --- | --- | --- |
| Data | Patient, plus the first 20 of a few resource types | 20 patient-scoped searches across 18 resource types, paged, with the visit's doctor, clinic and location included |
| Views | One page of lists | Timeline, visit detail, lab results with ranges and trend charts, health problems, care plans, procedures, appointments, medications, everyday needs, new-patient form, share, emergency summary, profile |
| Languages | English | English and Spanish |
| Relationships | None | Diagnoses, medications, notes, procedures, results and lab reports joined to the visit they came from; fills joined to prescriptions |
| Privacy | Shared everything | Therapy, mental-health and social-needs records are private by default and left out of sharing unless the patient includes them |
| Missing data | Showed "None recorded" | Distinguishes "could not be loaded" from "none found", warns when results may be incomplete |
| IPS and SMART Health Link | Unresolved references, no expiry, all records | Current information only, references that resolve, section narratives, expiry, optional passcode, delete link |

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 launcher (`https://launch.smarthealthit.org/v/r4/sim/…/fhir`), which serves Synthea synthetic patients.

**Code that requests the data:** `loadFromServer()` in `index.html`. After sign-in it reads the Patient with `client.patient.read()`, then runs these searches in parallel with `client.request(url, { pageLimit, flat: true })`. Every search uses `patient=<id>`, where the id comes from the authorized token response, never a hard-coded value.

| Search | Used for |
| --- | --- |
| `Encounter?patient=…&_sort=-date&_count=100&_include=Encounter:location&_include=Encounter:participant&_include=Encounter:service-provider` | The timeline and visit pages; `_include` returns the visit's Location (name and address), Practitioner (doctor) and Organization (clinic) in the same response |
| `Condition?patient=…` | Diagnoses on visits, emergency summary, IPS problem list, social-need findings (ICD-10 Z55–Z65) |
| `MedicationRequest?patient=…&_include=MedicationRequest:medication` | Medications and their drug names |
| `MedicationDispense?patient=…` | Pharmacy fill dates |
| `MedicationStatement?patient=…` | Self-reported medications |
| `Observation?patient=…&category=laboratory` | Lab results, ranges and history |
| `Observation?patient=…&category=vital-signs` | Height and blood pressure |
| `Observation?patient=…&category=survey` and `category=social-history` | Needs screening answers, and social history for About you: smoking status (LOINC 72166-2), work (67875-5), education (82589-3), household size (63512-8), income (63586-2), veteran status (93034-7) |
| `DiagnosticReport?patient=…` | Lab reports that group results, and doctor's notes stored as a report with the note text in `presentedForm` |
| `DocumentReference?patient=…` | Doctor's notes (inline base64 or fetched by URL from Binary) |
| `Procedure?patient=…`, `AllergyIntolerance?patient=…` | Visit details, allergies |
| `Immunization?patient=…` | The Vaccines screen: `vaccineCode` (grouped by CVX code), `occurrenceDateTime`, `status` and `statusReason` (not given), `primarySource`/`reportOrigin` (reported), `location`, `performer`, `lotNumber`, `site`, `protocolApplied` (dose number) |
| `Coverage?patient=…` | Insurance company, plan, member ID and start date |
| `ExplanationOfBenefit?patient=…&_sort=-created&_count=5` | The insurer on the latest claim, used only when there is no Coverage |
| `CarePlan?patient=…`, `Goal?patient=…` | Care plans: `title`, `status`, `period`, `author`, `addresses` (the Conditions it treats), `activity.detail` (what to do and its status), `goal`. Goals: `description`, `achievementStatus`, `target.measure` (a LOINC code, matched to the patient's results) and `target.detailQuantity` |
| `ImagingStudy?patient=…` | Scans: `modality`, `series.bodySite`, number of images. A study whose `procedureReference` points to a Procedure is shown on that procedure, not twice |
| `Appointment?patient=…&date=ge<today>&_sort=date` | Upcoming appointments: `start`, `end`, `serviceType`, `description`, and the doctor and Location among the `participant` actors |
| `Practitioner/<id>`, `Organization/<id>` | The primary care doctor and clinic named in `Patient.generalPractitioner`, read directly when they did not come back with the visits |

**How the resources relate and how the app uses them** (`buildModel()` in `index.html`). The Encounter is the hub. Its `participant.individual` points to the doctor (Practitioner), `location.location` to the Location, and `serviceProvider` to the clinic (Organization); the visit page shows the doctor, the location name and address, and the clinic, or "Not recorded" when the record has none. The Patient resource also gives the demographics: `address`, `telecom`, `communication` (preferred language), `maritalStatus`, and the US Core `race`, `ethnicity` and `birthsex` extensions. Doctor's notes come from DocumentReference and from non-lab DiagnosticReports with `presentedForm`; when the same note is stored both ways it is shown once. The Patient's `generalPractitioner` names the primary care doctor and clinic; the newest active Coverage gives the insurance. Each Condition, MedicationRequest, Observation, Procedure and DiagnosticReport that has `encounter` pointing to it, and each DocumentReference with `context.encounter`, is attached to that visit. A DiagnosticReport's `result` list points to its Observations. A MedicationDispense's `authorizingPrescription` points to the MedicationRequest it filled. Repeat MedicationRequests for the same drug are grouped into one medication. Lab Observations are compared with their own `referenceRange` and `interpretation`; past values are matched by LOINC code. Trend charts group lab and vital-sign Observations by LOINC code; blood pressure panels are split into systolic and diastolic lines. A Goal whose target measure matches a test's LOINC code is shown on that test's chart. Profile picks the latest height (LOINC 8302-2), blood pressure panel (85354-9, with systolic 8480-6 and diastolic 8462-4 components), HDL (2085-9) and LDL (13457-7 or 18262-6).

## Requirement 3: SMART workflow and settings

Library: [fhirclient.js 3.0.1](https://github.com/smart-on-fhir/client-js), loaded from jsDelivr in both pages.

| Component | In this app |
| --- | --- |
| **Launch type** | Standalone patient launch. The app starts at `launch.html`, not inside an EHR. The server comes from the `iss` the app sets itself; the launch context (which patient) is chosen by the user at the sandbox login and returned with the access token as `patient`. `launchOptions[0] = 3` tells the sandbox simulator to act as a patient standalone launch. |
| **FHIR server base URL (`iss`)** | `https://launch.smarthealthit.org/v/r4/sim/<options>/fhir`, built in `launch.html` lines 17–20. `<options>` is the base64url-encoded launch settings the sandbox reads. fhirclient discovers the authorization server by fetching `<iss>/.well-known/smart-configuration` (falling back to the CapabilityStatement at `<iss>/metadata`), which gives the `authorization_endpoint`, `token_endpoint` and supported PKCE methods. |
| **Client ID** | `my_web_app` (line 25). A public identifier that tells the authorization server which app is asking. It is not secret. A **client secret** would be a password for a confidential server-side app; this browser app has none, because anything in a web page is public, and it uses PKCE instead. An **access token** is different again: a short-lived credential issued after the patient signs in, sent with each FHIR request. |
| **Scopes** | Lines 26–49. `openid fhirUser`: identify the signed-in user (an ID token with a `fhirUser` reference). `launch/patient`: ask the server to have the user pick a patient and return that patient's id. `patient/<Type>.read`: read that resource type for the selected patient only: Patient, Observation, Encounter, Condition, AllergyIntolerance, MedicationRequest, MedicationDispense, MedicationStatement, DiagnosticReport, DocumentReference, Procedure, Immunization, Practitioner, Organization, Location, Coverage, ExplanationOfBenefit, CarePlan, Goal, ImagingStudy, Appointment. Practitioner, Organization and Location are the visit's doctor, clinic and place; Coverage and ExplanationOfBenefit name the insurance; the last four feed the care plan, procedures and appointments screens. Each matches data the app reads and nothing more. **Granted scopes may differ**: the server or the user can grant fewer, and the granted list is in the token response. If a search is refused, the app shows that those records could not be loaded instead of treating them as empty. |
| **Redirect URI** | `index.html` (line 50), which fhirclient resolves to `https://temiobembe.github.io/Smart-App/index.html` (the picker in `launch/` uses `../index.html` for the same URL). The authorization server sends the browser and the one-time code here, so it must match the URL registered for the client: that stops a code being delivered to another site. The same value is sent again in the token request. The sandbox accepts any redirect URI; a real EHR requires an exact match with the registered value. |
| **Starting authorization: `FHIR.oauth2.authorize()`** | `launch.html` lines 24–51. It fetches the SMART configuration, creates a random `state` and a PKCE code verifier and challenge, saves them in `sessionStorage`, and redirects the browser to the `authorization_endpoint` with `response_type=code`, `client_id`, `scope`, `redirect_uri`, `aud` (the FHIR server), `state` and `code_challenge`. |
| **Completing authorization: `FHIR.oauth2.ready()`** | `index.html` line 1540, in `boot()`. The sandbox redirects back to `index.html?code=…&state=…`. `ready()` checks `state` against the saved value, then POSTs to the `token_endpoint` with `grant_type=authorization_code`, the `code`, the `redirect_uri` and the PKCE `code_verifier`. The response holds the `access_token`, `expires_in`, granted `scope`, `patient` id and `id_token`. fhirclient stores it for this tab, removes the code from the address bar, and returns a `client`. |

**End to end:** `launch.html` → redirect to the sandbox's authorize page with the client ID, scopes, redirect URI, state and PKCE challenge → patient signs in and picks a patient → redirect to `index.html` with a one-time authorization code → `ready()` exchanges the code (plus the PKCE verifier) for an access token and the patient id → `loadFromServer()` calls `client.request("Encounter?patient=<id>…")` and the other searches; fhirclient adds `Authorization: Bearer <access token>` to each request, and the server returns only that patient's data within the granted scopes.

## Requirement 4: Accurate and understandable information

**How information is presented.** Plain-language screens instead of raw codes: visits by date with the clinician and clinic; diagnoses with their ICD-10 or SNOMED code shown beside the name; lab values with units, a bar showing where the value sits against the lab's range, "Above range" or "Below range" in words (not only color), and past values; medications as prescribed, filled and status steps; dates in full words.

**Missing or unavailable data** (`anyFailed()` and `emptyMessage()` in `index.html`):

- A search that fails or is refused is never shown as "none". The emergency summary says, for example, "Allergy records could not be loaded from your record. This does not mean there are none."
- A search that returns nothing says "None found in the records this app could read. That does not mean there are none."
- The timeline shows a warning when any search failed, and when a search stopped at its page limit so older records may be missing. Profile lists which ones.
- Vaccine doses with status `not-done` show "Not given" with the reason and never count as given; doses with `primarySource: false` say they were reported, not given by that clinic.
- Demographics the record doesn't contain show "Not recorded" (for example race or smoking status), not a guess. If no notes are found, the Notes screen says "No doctor's notes were found in your record. Some clinics don't share notes online."
- A visit with no doctor or location in the record shows "Not recorded". When the record has no primary care provider or insurance, Profile says "Not in your record. That doesn't mean you have none." Insurance taken from a claim says which claim; anything the patient entered is labeled "Added by you".
- Missing values show "Not recorded"; a result without a reference range says "No reference range from the lab" and is not marked high or low; a medication with no fill on record says "No fill on record" (not "never filled").
- Lab trends shade the lab's range only when the lab sent one, mark points outside it with a hollow marker and the words "Above range" or "Below range", and offer the same values as a table. Results from different labs may use different methods, and the screen says so.
- A prescription still marked active but not prescribed or filled in six months asks "Still taking this?" rather than being shown as current without question. The patient's answer never changes the record.
- Screens for care plans, procedures, appointments and goals use the same "could not be loaded" and "none found" wording. Appointment and imaging searches are optional on many servers, so a refusal only shows on those screens.
- In Spanish, the app's own words are translated; diagnoses, drug names and notes stay as the clinic wrote them, and the Profile screen says so.
- In the shared IPS, an empty section says why: could not be retrieved, withheld by the patient, or no entries found (which does not mean none).

**Limitations communicated in the app** (Profile, "What this app can't show"): it shows only what this one FHIR server returned; records at other clinics, labs or pharmacies are not included; an empty list does not mean the patient has none; results without a lab range are not flagged; the app cannot change records and does not give medical advice.

## Requirement 5: Responsible development

**Synthetic data.** The SMART Health IT sandbox serves Synthea-generated synthetic patients. The `?demo=1` mode uses fictional records written for this app (`demo-data.js` section of `index.html`). No real patient data is used anywhere, including in the recording.

**Secret protection.**

- The app is a public client: there is no client secret in the code or the repository. The client ID `my_web_app` is a public identifier.
- PKCE protects the authorization code exchange instead of a secret.
- Access tokens are never written in code, the README or the repository. fhirclient keeps the token in the browser's `sessionStorage` for that tab only; **Sign out** clears it, and it ends when the tab closes. The app never logs tokens.
- The SMART Health Link's management token and passcode stay in memory only and are never stored or logged.
- The recording does not open the browser's developer tools on stored tokens or request headers.

**Limitations.**

- One FHIR source at a time; no merging of records from several providers.
- Searches are paged and capped (for example 100 encounters per page, 3 pages), so very long histories may be cut off; the app warns when that happens.
- Sandbox only: `launch.html` points to the SMART sandbox. Real use needs a "find your provider" step and a client ID registered with each EHR.
- Visits, notes, medications, vaccines, check-in answers and primary care or insurance details the patient adds are stored only in that browser. They are not written to the FHIR server (the app has read-only scopes) and are not included in shared summaries.
- The SMART Health Link uses a public demo server meant for test data.
- Private-record detection uses keyword and code matching and can miss or over-match some records.
- Reads only; nothing is written back to the FHIR server.

## Requirement 6: Patient-facing "Kill the Clipboard" feature

**What it shares.** An International Patient Summary (IPS) built from the patient's record: active problems, active allergies, current medications with doses, immunizations and the latest result of each lab test. Therapy and mental-health records and everyday needs are left out unless the patient switches them on.

**How it works** (`buildIps()`, `createHealthLink()` and `deleteHealthLink()` in `index.html`):

1. `buildIps()` builds a FHIR `Bundle` of type `document`: a `Composition` (LOINC 60591-5, "Patient summary Document") with sections for problems (11450-4), allergies (48765-2), medications (10160-0), immunizations (11369-6) and results (30954-2), each with readable narrative, followed by the resources themselves. Entries keep their server URLs so references between them resolve.
2. `createHealthLink()` encrypts the document in the browser (JWE, `dir` + `A256GCM`) with a new random 256-bit key, uploads only the encrypted file to the public SMART Health Links demo server (`api.vaxx.link`), and builds a `shlink:/` link that carries the server address, the key, the expiry and, if set, the passcode flag.
3. The app shows a QR code and a copyable link. The recipient scans it and the viewer (`viewer.tcpdev.org`) fetches the file, decrypts it with the key from the link and shows the summary. The server never sees the key or the unencrypted summary.
4. The patient chooses an expiry (24 hours, 7 days or 30 days) and an optional passcode, and can delete the link at any time.

**How it reduces repeated data entry.** Instead of writing medications, allergies and conditions on a clipboard at every new clinic, the patient shows a QR code. The clinic gets the same information straight from the patient's record, in a standard format (IPS) that systems can read, so nothing has to be recalled or retyped.

**New-patient form** (`buildIntake()` and `viewIntake()` in `index.html`). Before a visit the patient opens **Health → Fill out a new-patient form**. It is filled in from the record: name, date of birth, language, address, phone, emergency contact, primary care provider, insurance with member ID, allergies with reactions, current medications (leaving out any the patient said they stopped), active and past problems, surgeries and procedures, vaccines, smoking and alcohol. The patient types the reason for the visit, when it started, who the visit is with, and anything wrong or missing; these are saved on the device only. Private records are left out unless switched on. The patient can print it, download it, or share it by QR code. The shared version is an IPS document with three extra sections: Reason for visit (LOINC 29299-5, the patient's own words as narrative), History of procedures (47519-4) and Insurance (48768-6, with the Coverage resource). It uses the same encryption and link server as the summary link, but a separate link, labeled "Intake form for …".

**What works now:** building the IPS and the new-patient form, encryption, hosting on the demo server, QR code, viewer, expiry, passcode, deleting a link, and downloading the IPS or a full FHIR Bundle. **Planned:** the app's own SMART Health Links server for real data, combining records from several providers before sharing, and letting a clinic import the summary directly into its EHR.

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Standalone patient launch: builds the sandbox `iss` and calls `FHIR.oauth2.authorize()`. |
| `launch/launch.html` | Same launch, with the SMART patient browser to pick any sandbox patient. |
| `index.html` | Redirect target (English and Spanish). Calls `FHIR.oauth2.ready()`, loads the records and draws every screen. Styles, code and the demo data are inside the page. |
| `health.html` | Static hosting check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `prompts/` | Course prompts. |

Hosting: GitHub Pages, **Settings → Pages → Deploy from a branch → main → /(root)**.
