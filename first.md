``` mermaid

sequenceDiagram
    participant User
    participant Browser
    participant Server

    User->>Browser: Write note and click "Save"
    Browser->>Server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_in_spa
    Server->>Server: Save note
    Server-->>Browser: 201 Created
    Browser->>Browser: Update UI with new note (no page reload)

    

 ``` 
