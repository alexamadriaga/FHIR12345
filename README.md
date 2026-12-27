# FHIR Without Borders

*Your health. Your history. Anywhere.*

A patient-facing SMART on FHIR app. A patient signs in, follows their lab results over time, prepares notes for a visit and shares key measurements with a provider by QR code.

| | |
| --- | --- |
| **App, start here** | https://alexamadriaga.github.io/FHIR12345/launch.html |
| **Source code** | https://github.com/alexamadriaga/FHIR12345 |
| **Sandbox** | SMART Health IT R4 (`launch.smarthealthit.org`), synthetic patients only |
| **Launch mode** | Patient standalone launch |

## Launch instructions

You need no account, password or settings. The app already holds its public configuration values.

1. Open **https://alexamadriaga.github.io/FHIR12345/launch.html**. Don't start from the SMART launcher website.
2. Wait for the patient list to load. Type `Greenfelder` and choose **Herschel Hans Greenfelder**, who has a long lab history. Any other patient also works.
3. Click **Review access**. The page lists what the app will read.
4. Click **Allow access**. The browser goes to the SMART Health IT authorization server and returns to the app.
5. **A successful launch shows** the patient's name, gender, birth date and age, followed by **Recent results** and **Lab results & trends**.
6. **Try this first:** type `glucose` in **Search labs**. Dated glucose results and graphs appear. Click **Clear** to see everything again.
7. To try sharing, click **Share record**, then **Create SMART Health Link**. See [Requirement 6](#requirement-6-kill-the-clipboard-feature).

Click **Sign out** before choosing another patient.

> The home page also offers 20 fictional patients that open without sign-in. Those are built in the browser and **do not use SMART or a FHIR server**. Use the steps above to review the SMART workflow.

## Requirement 1: Working app and clear purpose

**Who it is for:** patients. A caregiver can help with the notes.

**Problem:** results from different visits are hard to compare, and patients have to remember and repeat their history at each appointment.

**What the user can do:**

- See personal details and the latest height, weight, BMI, blood pressure, HDL and LDL.
- Search labs by name or code and follow each test on a graph.
- Add lab results from a PDF or by hand. They are marked "Patient-entered · Unverified".
- Keep medications, care notes and sample documents for the visit.
- Print results, or share selected measurements with a SMART Health Link and QR code.

**What changed from the starter app:** the starter signed in, listed short summary sections and created a health link. This version adds:

- the patient search and access review screens
- the lab timeline, graphs, search and change since the last reading
- weight history and BMI
- PDF and manual lab entry
- medications, care notes and documents
- a passcode and 24-hour expiry on shared links
- wording that separates missing data from failed requests

It also narrows access. The starter requested allergies, conditions, medications and immunizations. This version requests only the patient and observations.

## Requirement 2: FHIR data retrieval and use

The app reads FHIR R4 data from the SMART Health IT sandbox. `{id}` is the patient ID returned with the access token.

| Resource | Request | How the app uses the response |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name, gender, birth date and calculated age. |
| Observation, key measurements | `GET Observation?patient={id}&code=8302-2,55284-4,18262-6,...` | The newest height, weight, BMI, blood pressure, HDL and LDL, plus the weight graph. |
| Observation, lab history | `GET Observation?patient={id}&category=laboratory` | The searchable timeline and graphs. |

**Where the code is:** in `index.html`, `start()` reads the Patient and `results()` requests and filters the Observations. `timeline()` and `drawCharts()` display them.

**How the resources relate:** each Observation points to its Patient through `subject.reference`. The app searches with the authorized patient's ID and then skips any Observation whose `subject` is a different patient. It follows every page of results.

**How the data is processed:** the app identifies measurements by LOINC code and picks the newest by date. Some measurements have more than one code. For example, most sandbox patients record blood pressure as `55284-4` and LDL as `18262-6`, so the app also accepts `85354-9` and `13457-7`. It skips observations marked `cancelled` or `entered-in-error`. Readings share a graph only when the test, specimen, method and unit match.

**Before sign-in:** `launch.html` also requests `GET Patient?_elements=name&_count=1000` from the sandbox's open endpoint to fill the patient list. This is a demo convenience. All of the record shown after sign-in comes from the authorized requests above.

## Requirement 3: SMART workflow and settings

The app uses the [`fhirclient`](https://github.com/smart-on-fhir/client-js) JavaScript library, version 3.0.1.

| Component | This app |
| --- | --- |
| **Launch type** | Patient standalone. It starts from the app's own `launch.html`, not from inside an EHR. The app supplies the server address, and the server returns the patient in context. |
| **FHIR server base URL (`iss`)** | `https://launch.smarthealthit.org/v/r4/sim/{options}/fhir`. `{options}` is an encoded list of simulator settings, including the chosen patient. The library reads the server's SMART configuration to find its authorization and token addresses. |
| **Client ID** | `my_web_app`. It publicly names the app. It is not a secret, which would prove the app's identity, or an access token, which grants access to data. |
| **Scopes** | See the next table. |
| **Redirect URI** | `https://alexamadriaga.github.io/FHIR12345/index.html`, written as `index.html` in the code. The browser returns here after authorization. A production server accepts only an address registered for the app, so that a code can't be sent elsewhere. The sandbox does not require registration. |
| **Starting authorization** | `FHIR.oauth2.authorize()` in `authorize()` in `launch.html`. |
| **Completing authorization** | `FHIR.oauth2.ready()` in `start()` in `index.html`. |

| Scope | Why it is requested |
| --- | --- |
| `launch/patient` | Asks the server to tell the app which patient is in context. |
| `openid fhirUser` | Asks for the identity of the signed-in user. The app does not display it. |
| `patient/Patient.read` | Read this patient's details. |
| `patient/Observation.read` | Read this patient's measurements and labs. |

A server can grant fewer scopes than an app requests. If it refuses Observation access, the search fails and the app says the results could not be loaded.

**Step by step:**

1. The user clicks **Allow access** and `FHIR.oauth2.authorize()` runs.
2. The library finds the server's authorization and token addresses. It creates a random `state` and a PKCE code verifier, then sends the browser to the authorization server.
3. The server returns the browser to `index.html` with a short-lived authorization `code` and the `state`.
4. `FHIR.oauth2.ready()` checks the `state` and sends the `code` and PKCE verifier to the token address. It receives an access token and the patient ID.
5. `client.patient.read()` and `client.request()` send FHIR requests with that token in the `Authorization: Bearer` header.

```mermaid
sequenceDiagram
    participant B as launch.html
    participant A as Authorization server
    participant I as index.html
    participant F as FHIR server
    B->>A: authorize() with client ID, scopes, redirect URI, PKCE challenge
    A->>I: Redirect with code and state
    I->>A: ready() sends code and PKCE verifier
    A->>I: Access token and patient ID
    I->>F: GET Patient and Observation with Bearer token
    F->>I: FHIR JSON
```

**Sandbox simplification:** the app shows its own access review screen, then sets the simulator's `skip_login` and `skip_auth` options so the sandbox's login and approval pages don't appear. The redirect, authorization code and token exchange still happen. In a real system, the health organization's server would handle login and consent.

## Requirement 4: Accurate and understandable information

- Labels use everyday names. Values appear with their unit and date.
- Reference ranges come from the result itself or from a source linked beside it. The page notes that a personal treatment goal may differ.
- Patient-entered results stay marked as unverified.
- BMI is labelled "Calculated BMI" when the app works it out from same-day height and weight.

| Situation | What the user sees |
| --- | --- |
| A value is missing | "Not recorded" |
| The measurements request fails but the lab request works | "Could not be loaded" on the missing cards, plus a notice |
| The lab request fails | A notice that lab history is incomplete |
| Both requests fail | A message that recent results could not be loaded. Personal details stay visible. |
| The searches return nothing | "This sandbox patient has no matching observations." |

"Not recorded" doesn't mean a result is normal or that a test was never done. The app does not load allergies, conditions or prescriptions from the record, and a notice on the page says that their absence doesn't mean there are none. Entries in **Medications** and **Care notes** are typed by the user and are not part of the medical record.

## Requirement 5: Responsible development

**Synthetic data:** sandbox patients are synthetic, and the 20 built-in profiles are fictional. Never enter real health information.

**Secret protection:** the app is a public browser client, so it has no client secret. The access token is requested at sign-in and kept in the browser tab's session storage. It is never written to this repository, and **Sign out** clears it. When recording, keep browser developer tools closed so that tokens stay off screen.

**Limitations:**

- It works only with the SMART Health IT sandbox. It is not connected to real health records.
- Access is read-only. Nothing the user enters is saved to the FHIR server.
- Notes, medications and imported labs disappear when the user signs out or closes the tab. Attached documents also disappear on refresh.
- PDF import can misread or miss a result, so each row must be checked. It can't read scanned pages.
- The app loads its libraries from a public CDN and needs an internet connection.
- It has not been reviewed for clinical, privacy or security use, and must not guide medical decisions.

## Requirement 6: Kill the Clipboard feature

**Applicable.** The app is for patients and creates a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) with a QR code.

**What it shares:** name, gender, birth date, and the latest height, blood pressure, HDL and LDL when available. The patient can also include earlier HDL and LDL readings. Weight, BMI, other labs, notes, medications and documents are not shared.

**How it works:**

1. The patient clicks **Create SMART Health Link**.
2. The browser copies those fields into a FHIR Bundle and encrypts it. The decryption key is part of the link.
3. The encrypted file is stored on the public Vaxx.link demo server with a passcode and a 24-hour expiry.
4. The app draws the QR code in the browser.

**What the recipient opens:** scanning the code opens a web viewer. After entering the passcode, the recipient can view the shared details and measurements. The passcode is the last four digits of the sample patient's OHIP number, or their birth year if none is listed.

**How it reduces repeated entry:** the provider receives coded values with units and dates, so the patient doesn't have to recall and rewrite them on a form.

**What works now:** creating, encrypting and sharing a link for sandbox patients.

**Planned improvements:** share a full International Patient Summary (the current file is a simple FHIR collection, not an IPS), let the patient choose each item, use a stronger passcode than a birth year, and let the patient cancel a link early.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Patient search, access review and SMART authorization. |
| `index.html` | Home page, OAuth redirect target and patient record. |
| `launch/launch.html` | Forwards an old bookmark to `launch.html`. |
| `health.html` | Forwards an old bookmark to Ontario Health811. |
| `prompts/` | AI prompt used during development. AI tools helped write this app. |

The app is static HTML with no build step. GitHub Pages serves it from the root of `main`.
