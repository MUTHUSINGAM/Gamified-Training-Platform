# Streamlit Cloud Deployment Troubleshooting

## If you get "installer returned a non-zero exit code" error:

### Solution 1: Check Streamlit Cloud Logs
1. Go to your app on Streamlit Cloud
2. Click on "Manage app" → "Logs"
3. Look for the specific error message
4. Common issues:
   - Package version conflicts
   - Memory/timeout during installation
   - Missing system dependencies

### Solution 2: Optimize requirements.txt

**Current optimized version** (already applied):
- Removed `pyttsx3` (doesn't work on cloud, made optional in code)
- Added version constraints to prevent conflicts
- Optimized torch version

### Solution 3: Use CPU-only PyTorch (if torch is the issue)

If the error is related to PyTorch, you can try:

1. **Option A**: Rename `requirements-lite.txt` to `requirements.txt`
   - This uses CPU-only PyTorch which is smaller and faster to install

2. **Option B**: Add to your requirements.txt:
   ```
   --extra-index-url https://download.pytorch.org/whl/cpu
   torch>=2.0.0,<2.2.0
   ```

### Solution 4: Reduce Package Size

If installation times out, try installing packages in stages:

1. **Minimal requirements** (core functionality):
   ```
   streamlit>=1.28.0
   requests>=2.31.0
   SpeechRecognition>=3.10.0
   nltk>=3.8.0
   wikipedia>=1.4.0
   textblob>=0.17.1
   ```

2. **Add ML packages** (if needed):
   ```
   sentence-transformers>=2.2.0
   torch>=2.0.0,<2.2.0
   numpy>=1.24.0,<2.0.0
   ```

### Solution 5: Check for Missing Dependencies

Some packages need system libraries. If you see errors about:
- **Audio libraries**: Already handled (pyttsx3 is optional)
- **SSL/certificates**: Usually auto-handled by Streamlit Cloud
- **System packages**: Add to `packages.txt` (if needed)

### Solution 6: Common Fixes

**Error: "No module named 'X'"**
- Add missing package to requirements.txt

**Error: "Failed building wheel for X"**
- Try updating the package version
- Check if package is compatible with Python 3.8-3.11

**Error: "Memory error" or timeout**
- Reduce package sizes (use CPU-only versions)
- Split installation into multiple requirements files

**Error: "Permission denied"**
- Usually not an issue on Streamlit Cloud
- Check if package needs special permissions

## Current Status

✅ **Fixed issues:**
- Made `pyttsx3` optional (falls back to gTTS or text display)
- Added version constraints to prevent conflicts
- Optimized torch version range

✅ **Code changes:**
- `fluency_practice.py` now handles missing pyttsx3 gracefully
- Uses gTTS as fallback for audio

## Next Steps

1. **Push the fixes** (already done ✅)
2. **Redeploy on Streamlit Cloud**:
   - Go to your app dashboard
   - Click "Reboot app" or wait for auto-redeploy
3. **Check logs** if it still fails
4. **Try requirements-lite.txt** if torch is the issue

## Still Having Issues?

Check the Streamlit Cloud logs for the specific error and:
1. Search for the error message online
2. Check package documentation for cloud compatibility
3. Consider using alternative packages that work better in cloud environments
