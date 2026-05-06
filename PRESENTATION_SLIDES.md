# Smart Agrocare - PPT Slide Content

## Slide 1: Title Slide
- Project Title: Smart Agrocare
- Tagline: AI-Driven Plant Disease Detection and Advisory Platform
- Team Members: [Add Names]
- Guide: [Add Faculty Name]
- Department / College: [Add Details]
- Academic Year: 2025-26

---

## Slide 2: Problem Statement
- Farmers often identify plant diseases late due to limited expert access.
- Manual diagnosis can be slow, inconsistent, and expensive.
- Lack of digital traceability for disease history and location trends.
- Need for a fast, simple, and mobile-first disease support system.

---

## Slide 3: Objectives
- Detect crop disease from leaf image using ML model.
- Provide disease details, remedies, and prevention guidance.
- Maintain user history (recent scans, reviews, marker logs).
- Enable community map markers for location-level awareness.
- Work in practical field conditions with resilient mobile UX.

---

## Slide 4: Contents (As Required)
1. Project Implementation
1.1 Architectural Design
1.2 Class Diagram
1.3 Entity Relationship Model
1.4 Sequence Diagram
1.5 Description of Technology Used
2. Conclusions
3. References

---

## Slide 5: 1.1 Architectural Design
### High-Level Architecture
```mermaid
flowchart LR
    U[Farmer/User - Mobile App] --> A[React Native App]
    A -->|Capture/Upload Leaf| B[Inference API - Flask]
    B --> C[PyTorch EfficientNet-B0 Model]
    C --> B
    B -->|Prediction + Confidence| A
    A --> D[(AsyncStorage - Local Data)]
    A --> E[Community Map Module]
    E --> D

    subgraph Mobile Layer
      A
      D
      E
    end

    subgraph AI Layer
      B
      C
    end
```

### Explanation
- Mobile app handles UI, camera/upload, and local persistence.
- Flask API receives image, runs model inference, returns top predictions.
- Rejection logic handles unclear/non-leaf inputs.
- App uses local storage for user data and scan history.

---

## Slide 6: 1.2 Class Diagram
```mermaid
classDiagram
    class AuthContext {
      +isReady: boolean
      +currentUser: UserProfile
      +login(email, password)
      +register(user)
      +logout()
    }

    class ConnectivityContext {
      +isInternetReachable: boolean
      +hasNetwork: boolean
      +isApiReachable: boolean
      +apiBaseUrl: string
    }

    class UserProfile {
      +id: string
      +fullName: string
      +email: string
      +password: string
      +phone: string
      +location: UserLocation
    }

    class RecentScan {
      +id: string
      +diseaseName: string
      +confidence: number
      +imagePath: string
      +scannedAt: number
    }

    class CommunityMarker {
      +id: string
      +userId: string
      +userName: string
      +diseaseName: string
      +latitude: number
      +longitude: number
      +city: string
      +pincode: string
      +createdAt: number
    }

    class ReviewRecord {
      +id: string
      +userNo: string
      +stars: number
      +description: string
      +date: string
    }

    AuthContext --> UserProfile
    UserProfile "1" --> "many" RecentScan
    UserProfile "1" --> "many" CommunityMarker
    UserProfile "1" --> "many" ReviewRecord
    ConnectivityContext ..> AuthContext
```

---

## Slide 7: 1.3 Entity Relationship Model (ER)
```mermaid
erDiagram
    USER ||--o{ RECENT_SCAN : creates
    USER ||--o{ COMMUNITY_MARKER : places
    USER ||--o{ REVIEW : writes

    USER {
      string id PK
      string fullName
      string email
      string password
      string phone
      string city
      string pincode
      float latitude
      float longitude
    }

    RECENT_SCAN {
      string id PK
      string userId FK
      string diseaseName
      float confidence
      string imagePath
      long scannedAt
    }

    COMMUNITY_MARKER {
      string id PK
      string userId FK
      string userName
      string diseaseName
      float latitude
      float longitude
      string city
      string pincode
      long createdAt
    }

    REVIEW {
      string id PK
      string userId FK
      int stars
      string description
      datetime date
    }
```

---

## Slide 8: 1.4 Sequence Diagram
```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant API as Flask API
    participant Model as EfficientNet-B0
    participant Store as AsyncStorage

    User->>App: Capture/Upload leaf image
    App->>API: POST /predict (base64 image)
    API->>Model: preprocess + inference
    Model-->>API: logits/probabilities
    API-->>App: predicted_class, confidence, top3

    alt valid prediction
      App->>Store: save recent scan
      App-->>User: show Disease Details
    else low confidence or unclear
      App-->>User: show retry/unclear message
    end
```

---

## Slide 9: 1.5 Description of Technology Used
### Technology Stack
- Frontend: React Native (Expo) + TypeScript
- What it does: Shows screens, takes leaf image, and manages user flow

- Backend: Flask API
- What it does: Receives image and sends prediction result to the app

- ML Core: EfficientNet-B0 using PyTorch
- What it does: Identifies the disease from the leaf image

- Support Features: AsyncStorage, react-native-maps, confidence check
- What they do: Save local records, show community markers, and improve result reliability

### Easy Explanation Line
- Frontend collects the image, backend connects the app to the model, and ML predicts the disease; support features handle storage, map view, and result quality.

---

## Slide 10: ML Model Pipeline
- Dataset preparation and class mapping
- Training with EfficientNet-B0 backbone
- Validation-based best model selection
- Artifact generation:
  - `best_model.pt`
  - `class_names.json`
  - `metrics.json`
- Inference flow:
  - preprocess -> model -> softmax -> top-k
  - confidence + margin-based rejection

---

## Slide 11: Key Modules Implemented
- Authentication module
- Disease scan and prediction module
- Disease catalog/details module
- Community map and marker module
- Feedback/review module
- Connectivity awareness module
- Recent scans module

---

## Slide 12: Output / Results
- Working mobile app with major screens integrated
- End-to-end flow from image input to disease advisory
- Persistent local records for user actions
- Model-backed prediction service operational on local server
- Improved usability for rapid field decision support

---

## Slide 13: Limitations and Future Scope
- Current inference uses local API server; cloud deployment pending
- Model coverage can be expanded to more crops/diseases
- Need multilingual support for wider farmer accessibility
- Add richer analytics dashboard and season trend insights
- Add expert verification workflow for uncertain cases

---

## Slide 14: 2. Conclusions
- Smart Agrocare demonstrates a practical AI + mobile solution for crop disease support.
- The system reduces diagnosis latency and improves field-level guidance access.
- Modular architecture supports future scalability in model, data, and UX.
- Project validates feasibility of combining on-ground farming workflows with modern AI tools.

---

## Slide 15: 3. References
- PyTorch Documentation: https://pytorch.org/docs/stable/
- Torchvision Models: https://pytorch.org/vision/stable/models.html
- Flask Documentation: https://flask.palletsprojects.com/
- React Native Docs: https://reactnative.dev/docs/getting-started
- Expo Docs: https://docs.expo.dev/
- Plant disease datasets (public research sources used during model development)

---

## Viva Quick Lines (Optional Speaker Notes)
- Why EfficientNet-B0: good accuracy-efficiency tradeoff for practical deployment.
- Why confidence rejection: prevents over-confident wrong advisory on unclear images.
- Why local storage: robust user experience even with unstable network.
- Why map markers: enables geo-context and community-level awareness.
