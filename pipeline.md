# Detection Pipeline Pseudocode

1. Ingestion
   - Accept video (MP4, MOV, WebM).
   - Store to object storage (local / S3).
   - Return job ID if asynchronous; or process synchronously for small files.

2. Preprocessing
   - Extract audio using ffmpeg (-ac 1 -ar 16000).
   - Extract frames at target fps (e.g., 15 fps) up to max_frames (e.g., 300).
   - For each frame:
     - Detect faces (e.g., RetinaFace) -> bbox + landmarks.
     - Align & crop face to standard input size (224x224).
     - Save face crops & mapping to original frame index & timestamp.

3. Model inference (parallelize detectors)
   - CNN Artifact Detector:
       Input: face crops.
       Model: XceptionNet / EfficientNet backbone + binary classification head (real/manipulated).
       Output: per-face probabilities, per-face heatmap via Grad-CAM (for explainability).
   - Lip-Sync Detector:
       Input: short windows of frames (n frames) + corresponding audio segment.
       Model: Visual speech embedding (3D CNN or ResNet+temporal aggregator) + audio encoder (wav2vec2-style) -> compute similarity / classifier.
       Output: window-level lip-sync mismatch score.
   - Audio-Visual Inconsistency:
       Input: entire audio and visual speaker embeddings.
       Model: map audio speaker embedding and visual identity embedding -> measure distance or classify mismatch.
       Output: global av inconsistency score.
   - Blink & Micro-expression:
       Input: facial landmarks + optical flow across frames of same face.
       Model: rule-based blink rate detector + small temporal CNN to detect abnormal micro-expression patterns.
       Output: blink anomaly score + per-frame anomaly flags.
   - Temporal Frame Consistency:
       Input: frame triplets / sequences.
       Model: compute optical flow consistency or temporal transformer anomaly detection.
       Output: per-frame temporal anomaly score.

4. Explainability signal extraction
   - For CNN detectors produce Grad-CAM heatmaps for suspicious frames.
   - For lip-sync produce waveform/viseme alignment plots.
   - For blink produce timeline and anomaly markers.

5. Fusion
   - Normalize per-detector outputs to 0..1.
   - Weighted fusion (weights tuned via validation).
   - Confidence = weighted_sum.
   - Map confidence to label thresholds:
       - confidence < 0.25 -> "real"
       - 0.25 <= confidence <= 0.6 -> "manipulated"
       - confidence > 0.6 -> "ai-generated"
     (Tune thresholds empirically.)

6. Output
   - Return structured JSON:
     - job_id, confidence (0..100), label, signals (per-detector %), explanation (natural language), suspicious_frames (indices, timestamps, bbox, evidence heatmap URLs)

Security note:
- Limit file sizes, use authentication and API keys, rate-limit endpoints, sanitize files, run ffmpeg in isolated containers, and avoid storing unnecessary PII.