### 0.4: New note diagram
#### sequenceDiagram depicting the situation where the user creates a new note on the page https://studies.cs.helsinki.fi/exampleapp/notes by writing something into the text field and clicking the Save button.

```mermaid
sequenceDiagram
  participant browser
  participant server

  browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
  activate server
  Note right of browser: Form submitted with action value /new_note and method POST
  server-->>browser: Status code 302 URL redirect
  deactivate server
  Note left of server: The server asks the browser to perform a new HTTP GET request to the address defined in the header's Location "/notes"

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
  activate server
  Note right of browser: The page reload causes three more http requests
  server-->>browser: HTML document
  deactivate server

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
  activate server
  server-->>browser: The css file
  deactivate server

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
  activate server
  server-->>browser: The JavaScript file
  deactivate server
  Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
  activate server
  server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ... ]
  deactivate server
  Note right of browser: The browser executes the callback function that renders the notes
```
### 0.5: Single page app diagram
#### sequenceDiagram depicting the situation where the user goes to the single-page app version of the notes app at https://studies.cs.helsinki.fi/exampleapp/spa.

```mermaid
sequenceDiagram
  participant browser
  participant server

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
  activate server
  server-->>browser: HTML document
  deactivate server
  Note right of browser: The form doesn't have action or method attributes

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
  activate server
  server-->>browser: The css file
  deactivate server

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
  activate server
  server-->>browser: The javascript file
  deactivate server
  Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

  browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
  activate server
  server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ... ]
  deactivate server
  Note right of browser: The browser executes the callback function that renders the notes
```
### 0.6: New note in Single page app diagram
#### sequenceDiagram depicting the situation where the user creates a new note using the single-page version of the app.

```mermaid
sequenceDiagram
  participant browser
  participant server

  browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
  Note right of browser: By using perventDefault while handling the form submit in the spa.js file we prevent the page from reloading
  Note right of browser: We handle the ui update before sending the request to the server in the spa.js file
  activate server
  server-->>browser: {message: "note created"}
  Note left of server: The server responds with 201 created status code and the message without reloading the page
  Note left of server: No other http requests since we prevented the page reload
```



