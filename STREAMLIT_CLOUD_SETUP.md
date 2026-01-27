# Streamlit Cloud Configuration

## Correct Settings for Deployment

When deploying on Streamlit Cloud, use these settings:

### Repository Settings:
- **Repository**: `Dharaneesh-ship/Gamified-AI-Learning-tool`
- **Branch**: `v1.1.0` (or `main`)

### App Settings:
- **Main file path**: `app.py`
- **App directory**: `Model Evalution Streamlit`

### Requirements File:
✅ `requirements.txt` is now available at **both locations**:
1. Repository root: `/requirements.txt` ✅
2. App directory: `/Model Evalution Streamlit/requirements.txt` ✅

Streamlit Cloud will automatically find and use the requirements.txt file.

## If You Still Get Path Errors:

If you see errors like `ERROR: Invalid requirement: 'Streamlit/requirements.txt'`:

1. **Check your App directory setting**:
   - It should be: `Model Evalution Streamlit` (with capital M and E)
   - NOT: `Streamlit` or `streamlit` or `Model Evalution Streamlit/`

2. **Verify the path**:
   - The app.py should be at: `Model Evalution Streamlit/app.py`
   - The requirements.txt should be at: `Model Evalution Streamlit/requirements.txt`

3. **Alternative**: If path issues persist, you can also set:
   - **App directory**: (leave empty)
   - **Main file path**: `Model Evalution Streamlit/app.py`

## Current Structure:

```
Gamified-AI-Learning-tool/ (repository root)
├── requirements.txt ✅ (for Streamlit Cloud)
└── Model Evalution Streamlit/
    ├── app.py
    ├── requirements.txt ✅ (also here)
    ├── pages/
    │   ├── fluency_practice.py
    │   ├── emotion_based_speaking.py
    │   ├── single_word_spark.py
    │   └── sentence_speech_challenge.py
    └── ... (other files)
```
