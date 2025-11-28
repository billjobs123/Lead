## Diagram 1: High-Level Architecture

### 5-Layer Horizontal Architecture

```mermaid
graph LR
    subgraph Client["CLIENT LAYER<br/>React 18.x + React Flow"]
        A1[Component Palette<br/>50+ Components]
        A2[Visual Canvas<br/>Drag & Drop]
        A3[Properties Panel<br/>Configuration]
        A4[Connection Editor<br/>Security Props]
        A5[Threat Panel<br/>Visualization]
        A6[Export Modal<br/>PNG/SVG/JSON/XML]
    end

    subgraph Gateway["API GATEWAY<br/>Spring Boot 3.1"]
        B1[REST API<br/>Endpoints]
        B2[GraphQL API<br/>Complex Queries]
        B3[WebSocket Server<br/>Real-time Collab]
        B4[JWT Authentication<br/>RBAC]
        B5[Rate Limiting<br/>Input Validation]
    end

    subgraph Logic["BUSINESS LOGIC"]
        subgraph VisualModel["Visual Model Service"]
            C1[Canvas State Manager]
            C2[Component Validator]
            C3[Connection Validator]
            C4[Auto-Layout Algorithms]
            C5[Import/Export Service]
        end
        
        subgraph ThreatEngine["STRIDE Threat Analysis"]
            D1[STRIDE Framework Mapper]
            D2[Attack Surface Calculator]
            D3[Data Flow Analyzer]
            D4[Trust Boundary Validator]
            D5[Threat Pattern Matcher]
        end
        
        subgraph ComplianceEngine["Compliance & Risk Engine"]
            E1[Dynamic Question Generator]
            E2[Compliance Calculator]
            E3[Risk Score Aggregator]
            E4[Recommendation Engine]
        end
    end

    subgraph Database["DATABASE<br/>MongoDB 5.x"]
        F1[(assessments<br/>diagram + analysis)]
        F2[(components_library<br/>Master Catalog)]
        F3[(threat_patterns<br/>Known Patterns)]
        F4[(users<br/>Accounts)]
        F5[(audit_logs<br/>History)]
        F6[(GridFS<br/>Large Files)]
    end

    subgraph Output["REPORT & OUTPUT"]
        G1[Visual Diagram Exporter<br/>PNG/SVG/JSON/XML]
        G2[PDF Report Generator<br/>25+ pages with diagram]
        G3[Excel Report Generator<br/>10 sheets]
        G4[Email Service<br/>Notifications]
        G5[Integration APIs<br/>JIRA/External]
    end

    Client -->|HTTPS<br/>WebSocket| Gateway
    Gateway -->|Service Calls| Logic
    Logic -->|CRUD<br/>Operations| Database
    Database -->|Query Results| Logic
    Logic -->|Report Data| Output
    Output -->|Download Files| Client

    style Client fill:#e3f2fd
    style Gateway fill:#c8e6c9
    style Logic fill:#ffe0b2
    style Database fill:#e1bee7
    style Output fill:#b2dfdb
```

---

## Diagram 2: Component Diagram

### Frontend, Backend, and Database Components

```mermaid
graph TB
    subgraph Frontend["FRONTEND - React 18.x"]
        subgraph Pages["Pages"]
            P1[Login Page]
            P2[Dashboard Page]
            P3[Diagram Editor Page]
            P4[Question Page]
            P5[Reports Page]
        end
        
        subgraph DiagramComponents["Diagram Components"]
            DC1[Component Palette]
            DC2[Visual Canvas<br/>React Flow]
            DC3[Properties Panel]
            DC4[Connection Editor]
            DC5[Threat Badge]
            DC6[Mini Map]
        end
        
        subgraph State["State Management - Redux"]
            S1[authSlice]
            S2[assessmentSlice]
            S3[diagramSlice]
            S4[threatSlice]
            S5[complianceSlice]
        end
        
        subgraph APIServices["API Service Layer"]
            AS1[authService]
            AS2[assessmentService]
            AS3[diagramService]
            AS4[threatService]
            AS5[exportService]
            AS6[graphqlClient]
            AS7[websocketClient]
        end
    end

    subgraph Backend["BACKEND - Spring Boot 3.1"]
        subgraph Security["Security Layer"]
            SEC1[JwtAuthenticationFilter]
            SEC2[JwtTokenProvider]
            SEC3[UserDetailsService]
            SEC4[SecurityConfig]
        end
        
        subgraph Controllers["Controllers"]
            CTRL1[AuthController<br/>/api/v1/auth]
            CTRL2[AssessmentController<br/>/api/v1/assessments]
            CTRL3[DiagramController<br/>/api/v1/.../diagram]
            CTRL4[ThreatController<br/>/api/v1/.../threats]
            CTRL5[ComplianceController<br/>/api/v1/.../compliance]
            CTRL6[ExportController<br/>/api/v1/.../export]
            CTRL7[GraphQLController<br/>/graphql]
            CTRL8[WebSocketController<br/>/ws]
        end
        
        subgraph Services["Services"]
            SVC1[AuthenticationService]
            SVC2[AssessmentService]
            SVC3[VisualModelService]
            SVC4[ThreatAnalysisService]
            SVC5[ComplianceService]
            SVC6[RecommendationService]
            SVC7[ReportGeneratorService]
            SVC8[AuditLogService]
        end
        
        subgraph Repos["Repositories"]
            REPO1[AssessmentRepository]
            REPO2[UserRepository]
            REPO3[ComponentLibraryRepository]
            REPO4[ThreatPatternRepository]
            REPO5[AuditLogRepository]
        end
    end

    subgraph Database["DATABASE - MongoDB 5.x"]
        DB1[(users)]
        DB2[(assessments)]
        DB3[(components_library)]
        DB4[(threat_patterns)]
        DB5[(audit_logs)]
        DB6[(GridFS<br/>fs.files + fs.chunks)]
    end

    P3 --> DC2
    DC2 --> DC1
    DC2 --> DC3
    DC2 --> DC4
    
    Pages --> State
    State --> APIServices
    
    APIServices -->|HTTPS/WS| Security
    Security --> Controllers
    Controllers --> Services
    Services --> Repos
    Repos --> Database

    style Frontend fill:#e3f2fd
    style Backend fill:#c8e6c9
    style Database fill:#e1bee7
```

---

## Diagram 3: Sequence Diagram

### User Creates Visual Threat Model with Drag & Drop (Complete Journey)

```mermaid
sequenceDiagram
    actor User
    participant Browser as Browser<br/>(Frontend)
    participant API as API Gateway<br/>(Backend)
    participant Visual as Visual Model<br/>Service
    participant STRIDE as STRIDE Threat<br/>Analysis
    participant Compliance as Compliance<br/>Engine
    participant MongoDB as MongoDB<br/>Database
    participant Report as Report<br/>Generator

    rect rgb(230, 240, 255)
        Note over User,MongoDB: PHASE 1: AUTHENTICATION
        User->>Browser: Login (username, password)
        Browser->>API: POST /api/v1/auth/login
        API->>MongoDB: Find user by username
        MongoDB-->>API: User record
        API->>API: Validate password
        API->>API: Generate JWT token
        API-->>Browser: JWT + user info
        Browser-->>User: Show Dashboard
    end

    rect rgb(255, 245, 230)
        Note over User,MongoDB: PHASE 2: CREATE ASSESSMENT
        User->>Browser: Click "New Threat Model"
        User->>Browser: Fill form (name, description)
        Browser->>API: POST /api/v1/assessments
        API->>MongoDB: INSERT assessment document
        MongoDB-->>API: assessment_id
        API-->>Browser: Assessment created
        Browser-->>User: Redirect to Diagram Editor
    end

    rect rgb(230, 255, 240)
        Note over User,MongoDB: PHASE 3: LOAD COMPONENT LIBRARY
        Browser->>API: GET /api/v1/components/library
        API->>MongoDB: FIND components_library
        MongoDB-->>API: 50+ component types
        API-->>Browser: Component catalog
        Browser-->>User: Display Palette & Canvas
    end

    rect rgb(255, 230, 240)
        Note over User,Report: PHASE 4: DRAG & DROP COMPONENTS
        User->>Browser: Drag "Web Browser" from palette
        User->>Browser: Drop at position (100, 50)
        Browser->>Browser: Create component node (comp_001)
        Browser->>API: POST /api/v1/assessments/{id}/diagram/components
        API->>Visual: Validate component
        Visual->>STRIDE: Analyze component for threats
        STRIDE->>MongoDB: Read threat_patterns
        MongoDB-->>STRIDE: Threat patterns
        STRIDE->>STRIDE: Match patterns & identify threats
        STRIDE-->>Visual: Threats: [Spoofing, Repudiation, DoS]
        Visual->>MongoDB: UPDATE assessment (push component)
        MongoDB-->>Visual: Component saved
        Visual-->>API: Component + threats
        API-->>Browser: Component created (3 threats)
        Browser-->>User: Display component with badge "⚠️ 3"
        
        Note over User,Browser: [User adds more components]<br/>API Gateway, Database<br/>(same process repeats)
    end

    rect rgb(240, 230, 255)
        Note over User,Report: PHASE 5: CREATE CONNECTIONS
        User->>Browser: Drag from Browser to API Gateway
        Browser->>Browser: Show Connection Editor
        Browser-->>User: Connection Editor modal
        User->>Browser: Configure:<br/>Type: API Call<br/>Protocol: HTTPS<br/>Data: Sensitive
        Browser->>API: POST /api/v1/assessments/{id}/diagram/connections
        API->>Visual: Validate connection
        Visual->>Visual: Check if crosses trust boundary
        Visual->>STRIDE: Analyze connection for threats
        STRIDE->>STRIDE: Detect: Crosses Untrusted → DMZ
        STRIDE->>STRIDE: Identify threats:<br/>• Man-in-the-Middle<br/>• Token Forgery
        STRIDE-->>Visual: Threats: 2 identified
        Visual->>MongoDB: UPDATE assessment (push connection)
        MongoDB-->>Visual: Connection saved
        Visual-->>API: Connection + threats
        API-->>Browser: Connection created (2 threats)
        Browser-->>User: Display connection (orange/red) "⚠️ 2"
    end

    rect rgb(255, 250, 230)
        Note over User,Report: PHASE 6: RUN COMPREHENSIVE ANALYSIS
        User->>Browser: Click "Analyze" button
        Browser->>API: POST /api/v1/assessments/{id}/analyze
        API->>STRIDE: Full diagram analysis
        STRIDE->>STRIDE: Run STRIDE framework
        STRIDE->>STRIDE: Calculate attack surface
        STRIDE->>STRIDE: Match threat patterns
        STRIDE->>STRIDE: Prioritize threats
        STRIDE->>MongoDB: Read/Write analysis results
        MongoDB-->>STRIDE: Analysis saved
        STRIDE-->>API: Analysis complete:<br/>• 6 total threats<br/>• Attack surface: 18<br/>• Risk: Medium
        API-->>Browser: Analysis results
        Browser-->>User: Display Analysis Panel
    end

    rect rgb(230, 255, 255)
        Note over User,Report: PHASE 7: ANSWER COMPLIANCE QUESTIONS
        Browser->>API: GET /api/v1/assessments/{id}/questions
        API->>Compliance: Generate questions from diagram
        Compliance->>MongoDB: Read diagram components
        MongoDB-->>Compliance: Component data
        Compliance->>Compliance: Generate context-specific questions
        Compliance-->>API: 25 questions
        API-->>Browser: Questionnaire
        Browser-->>User: Display questions
        User->>Browser: Answer questions
        Browser->>API: POST /api/v1/assessments/{id}/responses
        API->>Compliance: Calculate compliance score
        Compliance->>MongoDB: Save responses & score
        MongoDB-->>Compliance: Saved
        Compliance-->>API: Compliance: 78.5%, Risk: Medium
        API-->>Browser: Compliance results
        Browser-->>User: Show compliance dashboard
    end

    rect rgb(255, 240, 230)
        Note over User,Report: PHASE 8: EXPORT VISUAL DIAGRAM
        User->>Browser: Click "Export PNG"
        Browser->>API: GET /api/v1/assessments/{id}/export/png
        API->>MongoDB: FIND assessment (complete diagram)
        MongoDB-->>API: Diagram data
        API->>Report: Generate PNG (Puppeteer)
        Report->>Report: Render diagram as PNG (high-res)
        Report->>MongoDB: Store in GridFS
        MongoDB-->>Report: File ID
        Report-->>API: PNG file (2-5 MB)
        API-->>Browser: PNG download
        Browser-->>User: Download diagram.png
    end

    rect rgb(240, 255, 230)
        Note over User,Report: PHASE 9: GENERATE PDF REPORT
        User->>Browser: Click "Export PDF Report"
        Browser->>API: GET /api/v1/assessments/{id}/export/pdf
        API->>MongoDB: FIND assessment (all data)
        MongoDB-->>API: Complete assessment:<br/>• Diagram<br/>• Threats<br/>• Compliance<br/>• Responses
        API->>Report: Generate PDF (iText 7.x)
        Report->>Report: Build 25+ page report:<br/>• Cover<br/>• TOC<br/>• Executive Summary<br/>• Full-page Diagram<br/>• Component Analysis<br/>• STRIDE Analysis<br/>• Recommendations<br/>• Compliance Report<br/>• Appendices
        Report->>MongoDB: Store in GridFS
        MongoDB-->>Report: File ID
        Report-->>API: PDF file (5-20 MB)
        API-->>Browser: PDF download
        Browser-->>User: Download ThreatModel_Report.pdf
    end

    Note over User,Report: ✅ THREAT MODEL COMPLETE<br/>Total Steps: 93 interactions<br/>Time: ~15-20 minutes
```

---

## Diagram 4: Data Flow Diagram (DFD)

### Level 0 - Context Diagram

```mermaid
graph TB
    User[👤 User<br/>Assessor]
    External[🌐 External Integrations<br/>Optional<br/>JIRA, Email, TMT]
    
    subgraph System["THREAT MODELING SYSTEM"]
        Frontend[Frontend<br/>React 18.x]
        API[API Gateway<br/>Spring Boot 3.1]
        Logic[Business Logic<br/>Engines]
        DB[(MongoDB 5.x<br/>Database)]
        
        Frontend <--> API
        API <--> Logic
        Logic <--> DB
    end
    
    User -->|Login Credentials<br/>Assessment Data<br/>Diagram Components<br/>Questions & Responses| System
    System -->|JWT Tokens<br/>Diagrams<br/>Threat Analysis<br/>Compliance Scores<br/>Reports<br/>Exports| User
    
    External -->|Import Data<br/>JSON/XML/TMT| System
    System -->|Export Data<br/>Reports<br/>Tickets| External
    
    style User fill:#ffd54f
    style External fill:#81c784
    style System fill:#64b5f6
```

### Level 1 - Detailed Data Flow

```mermaid
graph TB
    User[👤 User]
    
    subgraph P1["Process 1.0<br/>Authentication & Login"]
        Auth[Authenticate User<br/>Generate JWT]
    end
    
    subgraph P2["Process 2.0<br/>Assessment Management"]
        AssessCreate[Create/Update<br/>Assessment]
    end
    
    subgraph P3["Process 3.0<br/>Visual Diagram Modeling"]
        DiagModel[Add/Update<br/>Components & Connections<br/>Draw Trust Boundaries]
    end
    
    subgraph P4["Process 4.0<br/>STRIDE Threat Analysis"]
        ThreatAnalysis[Analyze Components<br/>Analyze Connections<br/>Calculate Attack Surface<br/>Match Patterns<br/>Prioritize Threats]
    end
    
    subgraph P5["Process 5.0<br/>Compliance & Risk Assessment"]
        CompRisk[Generate Questions<br/>Save Responses<br/>Calculate Compliance<br/>Calculate Risk Score]
    end
    
    subgraph P6["Process 6.0<br/>Report Generation & Export"]
        ReportGen[Generate PDF<br/>Generate Excel<br/>Export PNG/SVG<br/>Export JSON/XML]
    end
    
    D1[(D1: users<br/>User Accounts)]
    D2[(D2: assessments<br/>Diagrams + Analysis)]
    D3[(D3: components_library<br/>Component Catalog)]
    D4[(D4: threat_patterns<br/>Known Patterns)]
    D5[(D5: audit_logs<br/>Action History)]
    D6[(D6: GridFS<br/>Exported Files)]
    
    User -->|1. Login Credentials| Auth
    Auth -->|Read User| D1
    Auth -->|2. JWT Token| User
    
    User -->|3. Create Assessment| AssessCreate
    AssessCreate -->|Write Assessment| D2
    AssessCreate -->|4. Assessment ID| User
    
    User -->|5. Add Components<br/>Drag & Drop| DiagModel
    DiagModel -->|Read Component Definitions| D3
    DiagModel -->|Update Diagram| D2
    DiagModel -->|6. Component Data| ThreatAnalysis
    
    ThreatAnalysis -->|Read Threat Patterns| D4
    ThreatAnalysis -->|Write Threats| D2
    ThreatAnalysis -->|7. Identified Threats| User
    
    User -->|8. View Threats<br/>Answer Questions| CompRisk
    CompRisk -->|Read/Write Responses| D2
    CompRisk -->|9. Compliance Score<br/>Risk Level| User
    
    User -->|10. Request Export<br/>PNG/PDF/Excel| ReportGen
    ReportGen -->|Read Complete Assessment| D2
    ReportGen -->|Write Exported File| D6
    ReportGen -->|11. Report Files| User
    
    Auth -.->|Log Action| D5
    AssessCreate -.->|Log Action| D5
    DiagModel -.->|Log Action| D5
    ThreatAnalysis -.->|Log Action| D5
    CompRisk -.->|Log Action| D5
    ReportGen -.->|Log Action| D5
    
    style P1 fill:#e3f2fd
    style P2 fill:#c8e6c9
    style P3 fill:#ffe0b2
    style P4 fill:#ffccbc
    style P5 fill:#f8bbd0
    style P6 fill:#b2dfdb
    style D1 fill:#d1c4e9
    style D2 fill:#d1c4e9
    style D3 fill:#d1c4e9
    style D4 fill:#d1c4e9
    style D5 fill:#d1c4e9
    style D6 fill:#d1c4e9
```

---

## Additional Mermaid Diagrams

### MongoDB Document Structure (Entity Relationship Style)

```mermaid
erDiagram
    ASSESSMENT ||--o{ COMPONENT : contains
    ASSESSMENT ||--o{ CONNECTION : contains
    ASSESSMENT ||--o{ TRUST-BOUNDARY : contains
    ASSESSMENT ||--o{ THREAT : identifies
    ASSESSMENT ||--o{ RESPONSE : includes
    ASSESSMENT ||--|| ANALYSIS : has
    ASSESSMENT ||--|| COMPLIANCE : has
    
    COMPONENT ||--o{ THREAT : has
    CONNECTION ||--o{ THREAT : has
    
    ASSESSMENT {
        ObjectId _id PK
        string assessmentName
        string applicationName
        string description
        object createdBy
        string status
        date createdAt
        date updatedAt
        object diagram
        object analysis
        array responses
        object compliance
    }
    
    COMPONENT {
        string id PK
        string type
        string subType
        string name
        object position
        object size
        string trustZone
        array securityControls
        array threatsIdentified
    }
    
    CONNECTION {
        string id PK
        string source FK
        string target FK
        string type
        string protocol
        object dataFlow
        boolean crossesTrustBoundary
        array threatsIdentified
    }
    
    TRUST-BOUNDARY {
        string id PK
        string name
        string zone
        array components
        string color
        object position
    }
    
    THREAT {
        string id PK
        string category
        string description
        string severity
        boolean mitigated
        string mitigation
    }
    
    RESPONSE {
        string questionId PK
        string componentId FK
        string responseValue
        string complianceStatus
        string comments
    }
    
    ANALYSIS {
        int attackSurfaceScore
        int totalThreatsIdentified
        object threatsBySeverity
        object threatsByCategory
    }
    
    COMPLIANCE {
        float overallScore
        string riskLevel
        object categoryBreakdown
    }
```

### STRIDE Threat Analysis Flow

```mermaid
graph TD
    Start[Start: Component or<br/>Connection Added] --> ReadPattern[Read Threat Patterns<br/>from MongoDB]
    
    ReadPattern --> ApplySTRIDE{Apply STRIDE<br/>Framework}
    
    ApplySTRIDE -->|S| Spoofing[Check Spoofing<br/>Authentication Flows<br/>Identity Verification]
    ApplySTRIDE -->|T| Tampering[Check Tampering<br/>Data Integrity<br/>Input Validation]
    ApplySTRIDE -->|R| Repudiation[Check Repudiation<br/>Logging<br/>Audit Trail]
    ApplySTRIDE -->|I| InfoDisc[Check Info Disclosure<br/>Encryption<br/>Data Classification]
    ApplySTRIDE -->|D| DoS[Check DoS<br/>Rate Limiting<br/>Resource Protection]
    ApplySTRIDE -->|E| EoP[Check Elevation<br/>Authorization<br/>Access Control]
    
    Spoofing --> Aggregate[Aggregate Threats]
    Tampering --> Aggregate
    Repudiation --> Aggregate
    InfoDisc --> Aggregate
    DoS --> Aggregate
    EoP --> Aggregate
    
    Aggregate --> TrustBoundary{Crosses Trust<br/>Boundary?}
    
    TrustBoundary -->|Yes| AddBoundaryThreats[Add Boundary-Specific<br/>Threats]
    TrustBoundary -->|No| PatternMatch
    
    AddBoundaryThreats --> PatternMatch[Match Known<br/>Threat Patterns]
    
    PatternMatch --> CalculateSeverity[Calculate Severity<br/>DREAD Scoring]
    
    CalculateSeverity --> Prioritize[Prioritize Threats<br/>Critical > High > Medium > Low]
    
    Prioritize --> SaveMongo[(Save to MongoDB<br/>Update Assessment)]
    
    SaveMongo --> Return[Return Threats<br/>to Frontend]
    
    Return --> DisplayBadge[Display Threat Badge<br/>⚠️ Count]
    
    style Start fill:#e3f2fd
    style ApplySTRIDE fill:#fff9c4
    style Spoofing fill:#ffccbc
    style Tampering fill:#ffccbc
    style Repudiation fill:#ffccbc
    style InfoDisc fill:#ffccbc
    style DoS fill:#ffccbc
    style EoP fill:#ffccbc
    style SaveMongo fill:#e1bee7
    style DisplayBadge fill:#c8e6c9
```

### Attack Surface Calculation Flow

```mermaid
graph LR
    Start[Start: Calculate<br/>Attack Surface] --> CountExt[Count External<br/>Components]
    
    CountExt --> ScoreExt[External × 3<br/>Weight: High Risk]
    
    ScoreExt --> CountBoundary[Count Trust<br/>Boundary Crossings]
    
    CountBoundary --> ScoreBoundary[Crossings × 2<br/>Weight: Medium Risk]
    
    ScoreBoundary --> CountSensitive[Count Sensitive<br/>Data Flows]
    
    CountSensitive --> ScoreSensitive[Sensitive × 2<br/>Weight: Medium Risk]
    
    ScoreSensitive --> CountIntegrations[Count External<br/>Integrations]
    
    CountIntegrations --> ScoreIntegrations[Integrations × 1<br/>Weight: Low Risk]
    
    ScoreIntegrations --> Sum[Sum All Scores]
    
    Sum --> Classify{Classify<br/>Risk Level}
    
    Classify -->|0-10| Low[Low Risk<br/>🟢 Green]
    Classify -->|11-20| Medium[Medium Risk<br/>🟡 Yellow]
    Classify -->|21-30| High[High Risk<br/>🟠 Orange]
    Classify -->|31+| Critical[Critical Risk<br/>🔴 Red]
    
    Low --> Save[(Save to MongoDB)]
    Medium --> Save
    High --> Save
    Critical --> Save
    
    Save --> Display[Display Attack<br/>Surface Score]
    
    style Start fill:#e3f2fd
    style Low fill:#c8e6c9
    style Medium fill:#fff9c4
    style High fill:#ffe0b2
    style Critical fill:#ffccbc
    style Save fill:#e1bee7
```

---

## How to Use These Mermaid Diagrams

### 1. **Render in Markdown/GitHub**
Simply copy the code blocks into your Markdown files. GitHub and many other platforms render Mermaid automatically.

### 2. **Mermaid Live Editor**
Visit: https://mermaid.live/
- Paste any diagram code
- Preview instantly
- Export as SVG/PNG
- Share with team

### 3. **VS Code Extension**
Install: "Markdown Preview Mermaid Support"
- Preview Mermaid in VS Code
- Edit and see live updates

### 4. **Notion, Confluence, Obsidian**
Most modern documentation tools support Mermaid natively.

### 5. **Convert to Other Formats**
Use Mermaid CLI to convert to:
- PNG (high resolution)
- SVG (scalable)
- PDF (for reports)

```bash
# Install Mermaid CLI
npm install -g @mermaid-js/mermaid-cli

# Convert to PNG
mmdc -i diagram.mmd -o diagram.png

# Convert to SVG
mmdc -i diagram.mmd -o diagram.svg
```

---

## Diagram Color Coding Guide

### High-Level Architecture
- **Light Blue** (#e3f2fd): Client Layer
- **Light Green** (#c8e6c9): API Gateway
- **Light Orange** (#ffe0b2): Business Logic
- **Light Purple** (#e1bee7): Database
- **Light Teal** (#b2dfdb): Report & Output

### Component Diagram
- **Light Blue** (#e3f2fd): Frontend components
- **Light Green** (#c8e6c9): Backend components
- **Light Purple** (#e1bee7): Database collections

### Sequence Diagram
- **Blue backgrounds**: Different process phases
- Alternating colors for visual separation

### Data Flow Diagram
- **Yellow** (#ffd54f): External entities (User)
- **Green** (#81c784): External integrations
- **Blue** (#64b5f6): System boundary
- **Purple** (#d1c4e9): Data stores

---
