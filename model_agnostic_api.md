# Garment Defect Detection Platform
## Model-Agnostic API & Pipeline Architecture (Final Document)

---

# 1. Executive Summary

This system is designed as a **model-agnostic defect detection platform** that allows internal switching between multiple AI pipelines without impacting external users.

### Key Capabilities
- Supports multiple pipelines:
  - Single YOLO
  - Ensemble (YOLO + PatchCore / PaDiM)
  - GFDD (YOLO + Swin + Anomaly + Color)
- Provides a **stable API interface**
- Enables **internal flexibility** without API changes

---

# 2. Core Design Principle

> The API remains constant while the underlying pipeline can be changed internally.

- No pipeline exposure to end users  
- No API contract changes when models evolve  
- Centralized control for developers  

---

# 3. System Architecture Overview

```
              +----------------------+
              |     Client / UI      |
              +----------+-----------+
                         |
              +----------v-----------+
              |      API Layer       |
              +----------+-----------+
                         |
              +----------v-----------+
              |  Pipeline Selector   |
              | (Config Driven)      |
              +----------+-----------+
                         |
   -------------------------------------------------------
   |                     |                               |
+--v---+        +--------v---------+           +----------v----------+
|YOLO  |        | Ensemble         |           | GFDD Pipeline       |
|Only  |        | (PatchCore/PaDiM)|           | (Hybrid AI System)  |
+------+        +------------------+           +---------------------+
                         |
              -------- Unified Output --------
                         |
              +----------v-----------+
              |   Response to Client |
              +----------------------+
```

---

# 4. Supported Internal Pipelines

| Pipeline Name | Description |
|--------------|------------|
| `single` | Single YOLO detection |
| `ensemble_patchcore` | YOLO ensemble + PatchCore |
| `ensemble_padim` | YOLO ensemble + PaDiM |
| `gfdd_patchcore` | GFDD + PatchCore |
| `gfdd_padim` | GFDD + PaDiM |

> These pipelines are **internal only** and not exposed via API.

---

# 5. API Design

## 5.1 Endpoint

```
POST /v2/detect
```

---

## 5.2 Request Format

### Multipart Request (Recommended)

| Field | Type | Required | Description |
|------|------|----------|-------------|
| image | file | ✅ | Input garment image |

---

### Example Request

```bash
curl -X POST "http://api/v2/detect" \
  -F "image=@garment.jpg"
```

---

## 5.3 Important Note

- ❌ No pipeline parameter is exposed  
- ✅ Pipeline is selected internally  

---

# 6. Internal Pipeline Selection

## 6.1 Config-Based Selection

```yaml
active_pipeline: gfdd_padim
```

---

## 6.2 Environment Variable

```bash
PIPELINE=ensemble_patchcore
```

---

## 6.3 Selector Logic

```python
pipeline = get_pipeline(config["active_pipeline"])
result = pipeline.run(image)
```

---

# 7. Output API Specification

## 7.1 Standard Response

```json
{
  "status": "success",
  "processing_time_ms": 120,
  "data": {
    "detections": [...],
    "classification": {...},
    "anomaly": {...},
    "color": {...}
  }
}
```

---

# 8. Output Field Definitions

## 8.1 Detections

```json
"detections": [
  {
    "bbox": [x1, y1, x2, y2],
    "confidence": 0.92,
    "class": "hole"
  }
]
```

---

## 8.2 Classification (GFDD Only)

```json
"classification": {
  "label": "defective",
  "confidence": 0.91
}
```

If not applicable:
```json
"classification": null
```

---

## 8.3 Anomaly (Binary Output)

```json
"anomaly": {
  "label": "Defect",
  "confidence": 0.87
}
```

**Possible Values:**
- `Defect`
- `No Defect`

---

## 8.4 Color Variation (Binary Output)

```json
"color": {
  "label": "Color Defect",
  "confidence": 0.89
}
```

**Possible Values:**
- `Color Defect`
- `No Color Defect`

---

# 9. Example Responses

## 9.1 Single YOLO

```json
{
  "status": "success",
  "processing_time_ms": 45,
  "data": {
    "detections": [...],
    "classification": null,
    "anomaly": null,
    "color": null
  }
}
```

---

## 9.2 Ensemble (PaDiM)

```json
{
  "status": "success",
  "processing_time_ms": 80,
  "data": {
    "detections": [...],
    "classification": null,
    "anomaly": {
      "label": "Defect",
      "confidence": 0.82
    },
    "color": null
  }
}
```

---

## 9.3 GFDD (PatchCore)

```json
{
  "status": "success",
  "processing_time_ms": 135,
  "data": {
    "detections": [...],
    "classification": {
      "label": "defective",
      "confidence": 0.93
    },
    "anomaly": {
      "label": "No Defect",
      "confidence": 0.88
    },
    "color": {
      "label": "Color Defect",
      "confidence": 0.91
    }
  }
}
```

---

# 10. Optional Debug Mode (Internal Use)

```json
{
  "debug": {
    "pipeline_used": "gfdd_padim",
    "latency": {
      "yolo": 30,
      "swin": 20,
      "anomaly": 40
    }
  }
}
```

---

# 11. Error Handling

```json
{
  "status": "error",
  "error_code": "INVALID_INPUT",
  "message": "Image not provided"
}
```

---

# 12. Key Benefits

## For Engineering
- Plug-and-play pipeline architecture  
- Easy experimentation  
- No API rewrites  

## For Product
- Stable interface  
- Improved accuracy over time  
- No user-side complexity  

## For Deployment
- Safe rollout of new models  
- Easy rollback  
- Supports A/B testing  

---

# 13. Final Takeaway

> This system transforms defect detection from a **fixed model pipeline** into a **flexible, scalable AI platform**.

- External API → Stable  
- Internal system → Fully flexible  
