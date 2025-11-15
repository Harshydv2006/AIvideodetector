# Training / Fine-tuning Procedure

1. Datasets (suggestions)
   - FaceForensics++ (FF++) — manipulated videos with multiple compression levels.
   - DFDC (DeepFake Detection Challenge).
   - Celeb-DF.
   - DeeperForensics.
   - VoxCeleb (for speaker embeddings, lip-sync).
   - LRS2 / LRS3 (for lip reading / audio-visual speech).
   - AVSpeech for audio-visual pretraining.

2. Preprocessing
   - Extract frames at 25 or 15 FPS depending on dataset.
   - Detect faces and align (RetinaFace / MTCNN); standardize crop size (224x224).
   - Normalize images to model input (ImageNet mean/std).
   - For audio, downsample to 16kHz mono; compute log-mel spectrograms or use wav2vec features.
   - Create synchronized samples for lip-sync: windows of N frames and corresponding audio slice.

3. Training specifics
   - CNN Artifact Detector:
       - Architecture: XceptionNet or EfficientNet-B3 backbone + binary head.
       - Loss: Binary Cross-Entropy with class weights (as datasets may be imbalanced).
       - Data augmentation: random brightness, motion blur, JPEG compression.
       - Optimizer: AdamW, lr=1e-4, weight decay 1e-6.
       - Scheduler: CosineAnnealingWarmRestarts or StepLR; train 10-50 epochs.
   - Lip-Sync Detector:
       - Architecture: Visual encoder (3D CNN / ResNet + temporal conv) and audio encoder (wav2vec2 or CNN for mel-spectrogram). Fusion via FC layers -> classifier for sync vs mismatch.
       - Loss: BCE or margin-based loss using contrastive negatives.
   - AVInconsistency:
       - Train speaker embedding models or use pretrained (ECAPA-TDNN) for audio; use face recognition model (ArcFace) for visual.
       - Compute distance and train a simple classifier on pairs (match vs mismatch).
   - Blink / Micro-expression:
       - Use temporal CNN on landmark sequences or lightweight transformer.
       - Optionally treat anomaly detection as one-class with autoencoder trained on real faces.
   - Temporal Frame Consistency:
       - Train on authentic videos to predict next frame; reconstruction errors may signal tampering.

4. Validation & Calibration
   - Use held-out validation from multiple datasets (mix compression levels).
   - Calibrate fusion weights with a validation set or use a small logistic regression on detector outputs.

5. Evaluation metrics
   - ROC-AUC, accuracy, precision, recall, F1, and EER (equal error rate).
   - Report per-dataset metrics and aggregated metrics.

6. Model storage
   - Save checkpoints with versioning. Keep metadata: dataset, date, hyperparams.