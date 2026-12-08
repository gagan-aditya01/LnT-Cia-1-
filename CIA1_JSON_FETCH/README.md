# CIA1_JSON_FETCH — Section A Practical Assessment

A simple HTML + JavaScript + JSON project for the **Server Integration and MongoDB Connectivity (CIA-1)** practical assessment. Each of the 10 Section A questions has its own folder containing a `.json` data file and a corresponding `.html` file that uses `fetch()` to load the JSON and log the output exclusively in the browser developer console.

## Folder Structure

```text
CIA1_JSON_FETCH/
├── Q1_JSON/                 (q1.json, q1.html)
├── Q2_XML/                  (q2.json, q2.html)
├── Q3_JSON_VS_XML/          (q3.json, q3.html)
├── Q4_JSON_ADVANTAGES/      (q4.json, q4.html)
├── Q5_AJAX/                 (q5.json, q5.html)
├── Q6_AJAX_RELOAD/          (q6.json, q6.html)
├── Q7_FETCH_METHOD/         (q7.json, q7.html)
├── Q8_JSON_PARSE_STRINGIFY/ (q8.json, q8.html)
├── Q9_THEN_METHOD/          (q9.json, q9.html)
└── Q10_CATCH_METHOD/        (q10.json, q10.html)
```

## How to Run Using VS Code Live Server

> **Why Live Server?** Opening an HTML file directly via `file://` causes browsers to block `fetch()` requests to local `.json` files due to CORS security policies. Serving the files over HTTP with **Live Server** resolves this.

1. Open the `CIA1_JSON_FETCH` folder in **Visual Studio Code**.
2. Install the **Live Server** extension (by Ritwick Dey) from the VS Code Extensions marketplace if it is not already installed.
3. Navigate to any question's HTML file (for example, `Q1_JSON/q1.html`).
4. Right-click inside the HTML editor and select **Open with Live Server** (or click **Go Live** in the bottom-right status bar and browse to the question folder).

## How to View the Output in Google Chrome

The webpage itself only shows the question heading; all JSON data and answers are printed to the browser console:

1. Right-click anywhere on the opened webpage in Google Chrome and click **Inspect** (or press `Cmd + Option + J` on macOS / `Ctrl + Shift + J` on Windows/Linux).
2. Click the **Console** tab at the top of the Developer Tools panel.
3. You will see output formatted like:

```text
----- QUESTION 1 -----
Question: What is JSON? Expand JSON.
Answer: JSON stands for JavaScript Object Notation. It is a lightweight data-interchange format used to store and exchange data between applications.
Relevant Info: {fullForm: 'JavaScript Object Notation', ...}
Fetched JSON Data: {questionNumber: 1, topic: 'JSON', ...}
```

## Testing Each Question Individually

Open each `.html` file via Live Server and check the **Console** tab for its corresponding question and answer:

| Question | HTML File | JSON File |
| :--- | :--- | :--- |
| Q1 | `Q1_JSON/q1.html` | `q1.json` |
| Q2 | `Q2_XML/q2.html` | `q2.json` |
| Q3 | `Q3_JSON_VS_XML/q3.html` | `q3.json` |
| Q4 | `Q4_JSON_ADVANTAGES/q4.html` | `q4.json` |
| Q5 | `Q5_AJAX/q5.html` | `q5.json` |
| Q6 | `Q6_AJAX_RELOAD/q6.html` | `q6.json` |
| Q7 | `Q7_FETCH_METHOD/q7.html` | `q7.json` |
| Q8 | `Q8_JSON_PARSE_STRINGIFY/q8.html` | `q8.json` |
| Q9 | `Q9_THEN_METHOD/q9.html` | `q9.json` |
| Q10 | `Q10_CATCH_METHOD/q10.html` | `q10.json` |
