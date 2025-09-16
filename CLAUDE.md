# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **ECG+PPG Multimodal Cardiac Analysis System** - a comprehensive AI-powered platform for cardiac analysis using ECG and PPG signals. The system provides arrhythmia detection, stroke risk assessment, and automated clinical report generation using a CNN-LSTM multimodal fusion architecture.

## Key Development Commands

### Environment Setup
```bash
# Install dependencies
pip install -r requirements.txt

# The project expects this directory structure (auto-created):
# project_root/
# ├── data/raw/               # MIT-BIH database files
# ├── data/processed/         # Processed datasets
# ├── models/                 # Trained model checkpoints
# ├── reports/               # Generated patient reports
# ├── logs/                  # Application logs
# └── src/                   # Source code
```

### Training and Development
```bash
# Run complete training pipeline (30-60 minutes)
python project_root/1.py

# Start development API server
uvicorn src.api:app --reload --port 8081

# Test API health
curl -X GET http://localhost:8081/health
```

### Docker Deployment
```bash
# Basic deployment
docker-compose up --build

# Training with GPU support
docker-compose --profile training up ecg-ppg-training

# Production with monitoring
docker-compose --profile production --profile monitoring up
```

### Testing
```bash
# Run API tests
python -m pytest tests/test_api.py

# Manual testing via API docs
# http://localhost:8081/docs (after starting server)
```

## Architecture Overview

### Core Components
- **MultiModalFusionNetwork** (`src/models.py`): CNN-LSTM architecture with separate branches for ECG and PPG signals
- **Training Pipeline** (`src/train.py`): Multi-task learning with early stopping
- **FastAPI Server** (`src/api.py`): Production-ready inference API with 6 endpoints
- **Report Generator** (`src/report.py`): Automated PDF/HTML clinical report generation
- **Explainability** (`src/explain.py`): SHAP analysis and attention visualization

### Data Flow
1. **Input**: 10-second ECG (360Hz) + PPG (125Hz) signal windows
2. **Preprocessing**: Bandpass filtering, normalization, resampling
3. **Model**: Dual CNN feature extraction → BiLSTM → Fusion layer
4. **Output**: Arrhythmia classification (5 classes) + stroke risk score
5. **Explanation**: SHAP feature importance + attention maps
6. **Report**: Clinical PDF with predictions, confidence, and recommendations

### Key Configuration
- **Main config**: `src/config.py` - all hyperparameters, paths, model settings
- **Model classes**: ["N", "S", "V", "F", "U"] (Normal, Supraventricular, Ventricular, Fusion, Unknown)
- **Signal specs**: ECG 360Hz, PPG 125Hz, 10-second windows
- **Training**: 30 epochs, early stopping, SMOTE for imbalanced data

## Important Patterns

### Model Architecture Pattern
All models inherit from `nn.Module` with consistent interfaces:
- `forward()` returns both classification logits and regression outputs
- Attention weights available via `get_attention_weights()`
- Modular CNN + LSTM branches for each signal type

### API Response Pattern
All endpoints return consistent JSON with:
- `patient_id`, `predictions`, `confidence_scores`
- `report_paths` and `download_links` for generated reports
- `processing_time` and `model_version` metadata

### Error Handling Pattern
- Comprehensive logging via `src/utils.py:setup_logging()`
- FastAPI exception handlers for graceful API errors
- Model checkpointing with automatic best model saving

## Development Notes

### Adding New Signal Types
1. Extend `MultiModalDataset` in `src/dataset.py`
2. Add preprocessing in `src/data_utils.py`
3. Modify fusion network in `src/models.py`
4. Update API schemas in `src/api.py`

### Model Training Best Practices
- GPU required for training (RTX 3080+ recommended)
- Use `seed_everything()` for reproducibility
- Monitor via logs in `logs/` directory
- Checkpoints saved automatically to `models/`

### API Development
- All endpoints include OpenAPI documentation
- Use Pydantic models for request/response validation
- Reports generated asynchronously, accessed via download endpoints
- Health checks available at `/health`

## External Dependencies

### Required Data
- **MIT-BIH Arrhythmia Database**: Download from PhysioNet to `data/raw/mit-bih-arrhythmia-database-1.0.0/`
- Synthetic PPG data generated automatically during training

### Hardware Requirements
- **Training**: CUDA-compatible GPU (8GB+ VRAM)
- **Inference**: CPU sufficient, GPU recommended for speed
- **Storage**: ~5GB for data + models + reports

### Production Considerations
- API runs on port 8081 by default
- Docker setup includes Redis caching and optional Nginx proxy
- Monitoring available via Prometheus/Grafana (--profile monitoring)
- SSL configuration expected in production profile

## Common Tasks

### Retrain Model
```bash
# Delete existing model and retrain
rm models/multimodal_*.pth
python project_root/1.py
```

### Generate Single Report
```bash
# Via API (server must be running)
curl -X POST http://localhost:8081/analyze -H "Content-Type: application/json" -d '{...}'
```

### Debug Training Issues
1. Check GPU availability: `torch.cuda.is_available()`
2. Monitor logs: `tail -f logs/training.log`
3. Reduce batch size in `src/config.py` if OOM errors
4. Verify data path in `DATA_RAW` config