Perfect — here is the **fully formatted, clean, professional Markdown HLD** you can paste **directly into your GitHub Wiki**.
It is structured exactly like real company HLD documentation.

---

# 🧩 **AI Auto Repair Cost Estimator – High-Level Design (HLD)**

*Version 1.0 – Python Implementation*

---

## 🟦 **1. Overview**

The **AI Auto Repair Cost Estimator** is a system that allows users to upload an image of a damaged vehicle and receive:

1. **Damage classification**
2. **Repair action suggestions**
3. **Estimated repair cost** (parts + labour)
4. **Recommended Ottawa-area shops (optional future feature)**

The platform uses **Python**, **FastAPI**, **OpenCV**, a **fine-tuned CV model**, and heuristics based on **Ottawa body shop pricing data**.

---

## 🟧 **2. System Goals**

### 🎯 Primary Goals

* Accept an image upload from frontend
* Detect vehicle damage location/type (scratch, dent, bumper, door, fender)
* Estimate repair complexity
* Output a cost range based on Ottawa pricing
* Provide clean API response for frontend

### 🎯 Secondary Goals (Phase 2–3)

* Multi-angle damage detection
* Estimate labour hours
* Integrate real shop pricing data
* Provide PDF estimate export

---

## 🟩 **3. System Architecture (High-Level)**

```
User
 └──> Frontend (React/Vue)
        └──> FastAPI Backend
                ├── Image Preprocessing (OpenCV)
                ├── Damage Classification Model
                ├── Cost Estimation Engine
                └── Response Formatter
                        └──> Frontend UI
```

---

## 🟪 **4. Components Breakdown**

### 🔹 **4.1 Frontend**

* Framework: React (or Vue)
* Handles:

  * Image upload
  * Preview
  * Loading state
  * Displaying estimated cost
* Communicates with backend via REST API

### 🔹 **4.2 Backend (FastAPI)**

* Endpoints:

  * `POST /estimate`
  * `POST /train-internal` (optional)
* Responsibilities:

  * Validate uploads
  * Save temporary images
  * Run preprocessing
  * Run ML model
  * Compute cost estimates
  * Return structured JSON

### 🔹 **4.3 ML Model**

* Model type (Option A): YOLOv8/YOLOv11 (damage detection)
* Model type (Option B): OpenAI Vision (fast prototype)
* Outputs:

  * Damage region bounding box
  * Damage class
  * Severity score

### 🔹 **4.4 Preprocessing Layer**

* Resize image
* Enhance contrast
* Normalize values
* Convert to model-compatible format

### 🔹 **4.5 Cost Estimator Engine**

Uses:

* Severity score
* Part involved (bumper, fender, hood, door)
* Regional pricing data

Example Ottawa baseline:

* Scratch repair: **$150–$400**
* Dent repair: **$200–$1,000**
* Bumper replacement: **$300–$1,200**
* Panel repaint: **$250–$600**

### 🔹 **4.6 Database (Optional – Phase 2)**

* Store previous predictions
* Store cost profiles
* Store user data (if login is added)

---

## 🟨 **5. API Design**

### **POST /estimate**

**Request:**
`multipart/form-data`

* `image`: JPEG/PNG file
* `vehicle_make`: optional
* `vehicle_model`: optional
* `vehicle_year`: optional

**Response Example:**

```json
{
  "damage_type": "Front bumper dent",
  "severity": "medium",
  "estimated_cost_range": {
    "min": 480,
    "max": 850
  },
  "confidence": 0.89,
  "timestamp": "2025-02-18T15:22:10Z"
}
```

---

## 🟦 **6. Data Flow**

### 1. User uploads image

### 2. Frontend sends file → FastAPI

### 3. Backend:

* Validates file
* Runs preprocessing
* Runs ML model
* Determines damage category
* Computes cost estimate
* Formats output

### 4. Frontend displays results

---

## 🟧 **7. Deployment Architecture**

### Backend:

* Python FastAPI
* Deploy on Render, Railway, or AWS EC2
* HTTPS enabled
* Model stored in container or mounted volume

### Frontend:

* Deploy on Netlify or Vercel
* Uses `.env` to connect to API endpoint

### Storage:

* Temporary images stored in `/tmp`
* No long-term storage needed initially

---

## 🟩 **8. Non-Functional Requirements**

### 🔐 Security

* Validate file types
* Limit upload size
* Sanitize filenames
* Disable persistent image storage
* HTTPS only

### ⚡ Performance

* Response time < 2 seconds
* Model inference optimized with ONNX

### 📈 Scalability

* Stateless backend
* Frontend + backend can scale independently

---

## 🟪 **9. Future Enhancements**

* Multi-image uploads
* Car panel segmentation
* OCR to detect license plate (for shop intake form)
* Real-time damage heatmaps
* User accounts + saved estimates
* Payment processing for shops
* Auto-generated PDF repair quote

---

## 🟦 **10. Project Folder Structure (Monorepo)**

```
ai-estimate-generator/
│
├── backend/
│   ├── app/
│   ├── models/
│   ├── services/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   └── public/
│
├── model/
│   ├── training/
│   ├── inference/
│   └── saved_models/
│
└── docs/
    ├── hld.md
    ├── architecture.md
    └── diagrams/
```
