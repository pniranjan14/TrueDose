# TrueDose System Architecture

Based on the provided reference image, here is the generated system architecture diagram tailored specifically for the **TrueDose** project. This diagram utilizes your existing stack (Django templates, Authentication, ML/CNN Models, OCR, JSON Databases, and SQLite).

```mermaid
flowchart TD
    %% Styling Classes
    classDef layerUI fill:#eef6fc,stroke:#7b9cbb,stroke-width:2px,color:#1a5f7a,font-weight:bold;
    classDef layerApp fill:#fceddf,stroke:#db9b6c,stroke-width:2px,color:#9a4a19,font-weight:bold;
    classDef layerDB fill:#e8f4eb,stroke:#86ab90,stroke-width:2px,color:#166534,font-weight:bold;
    classDef boxNode fill:#ffffff,stroke:#aab7c4,stroke-width:1px,color:#333333,border-radius:4px;
    classDef invisible fill:none,stroke:none,color:#333333;
    classDef footer fill:#2f4f7f,stroke:none,color:#ffffff,font-weight:bold,padding:10px;

    %% User Interface Layer
    subgraph UILayer [User Interface Layer]
        direction LR
        WebInt["💻<br/><b>Web Interface</b><br/>(Django & CSS)"]:::boxNode
        Space1["                     "]:::invisible
        Users["👥<br/><b>Users</b><br/>Patients & Admin"]:::boxNode
        WebInt ~~~ Space1 ~~~ Users
    end
    UILayer:::layerUI

    %% Application Layer
    subgraph AppLayer [Application Layer]
        direction LR
        Auth["🛡️<br/><b>Authentication Module</b><br/>Login & Registration"]:::boxNode
        ML["🤖<br/><b>Medicine Identification</b><br/>CNN Model Prediction"]:::boxNode
        Verify["🔍<br/><b>Verification Engine</b><br/>OCR & Barcode/QR"]:::boxNode
        Risk["⚠️<br/><b>Risk Assessment</b><br/>Allergies & Analysis"]:::boxNode
        
        Auth ~~~ ML ~~~ Verify ~~~ Risk
    end
    AppLayer:::layerApp

    %% Database Layer
    subgraph DBLayer [Database Layer]
        direction TB
        subgraph Databases [" "]
            direction LR
            UserRecords["🗄️<br/><b>User Records</b><br/>Profiles & Scan History"]:::boxNode
            Space2["                     "]:::invisible
            MedRecords["🗄️<br/><b>Medicine Information</b><br/>Drug DB & Class Labels"]:::boxNode
            UserRecords ~~~ Space2 ~~~ MedRecords
        end
        style Databases fill:none,stroke:none
        
        DBEngine["SQLite / JSON Data Store"]:::invisible
        Databases ~~~ DBEngine
    end
    DBLayer:::layerDB

    %% Inter-layer Connections
    UILayer <-- "Requests / Responses" --> AppLayer
    AppLayer <-- "Data Queries / Data Storage" --> DBLayer

    %% Footer Title
    SysArch["TrueDose System Architecture"]:::footer
    DBLayer --- SysArch
    
    linkStyle 0,1,2 stroke:#5d6d7e,stroke-width:2px;
```

### Layer Breakdown for TrueDose

1. **User Interface Layer:**
   - **Web Interface:** Powered by Django templates (`home.html`, `scan.html`, `result.html`) styled with CSS algorithms. 
   - **Users:** Patients scanning medicines and Admins managing the database.

2. **Application Layer:**
   - **Authentication Module:** Handles login, registration, and user profiles (`django.contrib.auth`).
   - **Medicine Identification:** Utilizes the integrated TensorFlow/Keras ML models (`predict_medicine`) to classify scanned images.
   - **Verification Engine:** Fallbacks and verifications utilizing OCR (`zxingcpp`) and database mapping for QR/Barcodes.
   - **Risk Assessment:** Health risk and allergy checking algorithm (`analyze_risk`) to flag dangerous medicines for the user.

3. **Database Layer:**
   - **User Records:** Stores the `UserProfile` and `ScanHistory` Django models.
   - **Medicine Information:** JSON data store comprising over 11,000 medicines, ingredient data, side effects, and barcode mapping (`medicine_info.json`, `barcode_mapping.json`).
   - Engine is powered by local file storage and **SQLite** (or PostgreSQL dynamically if configured).
