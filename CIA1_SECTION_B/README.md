# CIA1_SECTION_B — Server Integration and MongoDB Connectivity

Practical implementations for **Section B** (10 questions) of the **Server Integration and MongoDB Connectivity (CIA-1)** assessment. Each question lives in its own folder with an independent HTML file that logs all output exclusively to the browser's Developer Console.

## Folder Structure

```text
CIA1_SECTION_B/
├── Q1_CREATE_JSON_OBJECT/
│   └── q1.html
├── Q2_ACCESS_JSON_PROPERTIES/
│   ├── q2.html
│   └── q2.json
├── Q3_JSON_PARSE/
│   └── q3.html
├── Q4_JSON_STRINGIFY/
│   └── q4.html
├── Q5_CREATE_XML/
│   └── q5.html
├── Q6_AJAX_FETCH_REQUEST/
│   └── q6.html
├── Q7_FETCH_PHONE_NUMBER/
│   └── q7.html
├── Q8_DISPLAY_MULTIPLE_USERS/
│   └── q8.html
├── Q9_FETCH_COMPANY_INFORMATION/
│   └── q9.html
├── Q10_HANDLE_FETCH_ERRORS/
│   └── q10.html
└── README.md
```

## How to Open in VS Code & Use Live Server

1. Open **Visual Studio Code**.
2. Go to **File → Open Folder...** and select the `CIA1_SECTION_B` folder.
3. Open the **Extensions** view (`Cmd + Shift + X` on macOS), search for **Live Server** (by Ritwick Dey), and click **Install** if it is not already installed.
4. Open any question's `.html` file (for example, `Q2_ACCESS_JSON_PROPERTIES/q2.html`).
5. Right-click inside the editor and choose **Open with Live Server** (or click **Go Live** in the bottom-right status bar).

> **Note:** Running through Live Server (`http://127.0.0.1:5500/...`) is especially important for **Q2**, because browsers block `fetch("q2.json")` over `file://` due to CORS security rules. Questions **Q6–Q10** also require an active internet connection to reach `https://jsonplaceholder.typicode.com`.

## How to Open the Browser Console on macOS

- **Google Chrome:** Press `Cmd + Option + J` (or right-click anywhere on the page → **Inspect** → **Console** tab).
- **Safari:** Enable the Develop menu once via **Safari → Settings → Advanced → Show features for web developers**, then press `Cmd + Option + C` (or right-click → **Inspect Element** → **Console** tab).

## How to Run Each Question & Expected Console Output

Open each `.html` file using Live Server and check the **Console** tab:

1. **Q1 (`Q1_CREATE_JSON_OBJECT/q1.html`)**
   ```text
   ----- QUESTION 1 -----
   Complete Student Object: {name: 'Arun', age: 25, department: 'IT'}
   Name: Arun
   Age: 25
   Department: IT
   ```

2. **Q2 (`Q2_ACCESS_JSON_PROPERTIES/q2.html`)** — fetches `q2.json`
   ```text
   ----- QUESTION 2 -----
   Student Name: Priya
   Student City: Bangalore
   ```

3. **Q3 (`Q3_JSON_PARSE/q3.html`)**
   ```text
   ----- QUESTION 3 -----
   Parsed Object: {name: 'Ravi', age: 24}
   Student Name: Ravi
   ```

4. **Q4 (`Q4_JSON_STRINGIFY/q4.html`)**
   ```text
   ----- QUESTION 4 -----
   Original JavaScript Object: {name: 'Aditya', age: 21, city: 'Bangalore'}
   JSON String: {"name":"Aditya","age":21,"city":"Bangalore"}
   ```

5. **Q5 (`Q5_CREATE_XML/q5.html`)**
   ```xml
   ----- QUESTION 5 -----
   <?xml version="1.0" encoding="UTF-8"?>
   <student>
       <name>Kumar</name>
       <age>23</age>
       <department>CSE</department>
   </student>
   ```

6. **Q6 (`Q6_AJAX_FETCH_REQUEST/q6.html`)** — fetches `/users/1`
   ```text
   ----- QUESTION 6 -----
   User Name: Leanne Graham
   ```

7. **Q7 (`Q7_FETCH_PHONE_NUMBER/q7.html`)** — fetches `/users/3`
   ```text
   ----- QUESTION 7 -----
   User Name: Clementine Bauch
   Phone Number: 1-463-123-4447
   ```

8. **Q8 (`Q8_DISPLAY_MULTIPLE_USERS/q8.html`)** — fetches `/users`
   ```text
   ----- QUESTION 8 -----
   All User Names:
   1. Leanne Graham
   2. Ervin Howell
   ... (10 users total)
   ```

9. **Q9 (`Q9_FETCH_COMPANY_INFORMATION/q9.html`)** — fetches `/users/4`
   ```text
   ----- QUESTION 9 -----
   Company Name: Robel-Corkery
   Website: kale.biz
   ```

10. **Q10 (`Q10_HANDLE_FETCH_ERRORS/q10.html`)** — fetches `/users/1` with `response.ok` & `.catch()`
    ```text
    ----- QUESTION 10 -----
    User Details Retrieved Successfully:
    Name: Leanne Graham
    Email: Sincere@april.biz
    Username: Bret
    Full User Object: {id: 1, name: 'Leanne Graham', ...}
    ```
    *(If the URL is unreachable or returns a non-OK HTTP status, `.catch()` logs `Fetch Error: Could not retrieve user details.` via `console.error()`.)*
