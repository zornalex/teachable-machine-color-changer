# 🎨 Teachable Machine Color Changer

A web application that uses your Teachable Machines image model to change the website's background color based on what the camera detects. The background changes when the model recognizes a class with at least 80% confidence.

## Features

- 📸 Real-time webcam access
- 🤖 TensorFlow.js model integration
- 🎨 Dynamic background color changes based on predictions
- 📊 Live confidence display for all classes
- 📱 Responsive design

## Colors

- **Class 1**: Blue (#3498db)
- **Class 2**: Green (#2ecc71)
- **Class 3**: Orange (#e67e22)

## Local Testing

Simply open `index.html` in your web browser. The browser will ask for camera permissions.

## Deploying to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and log in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `teachable-machine-color-changer`)
4. Choose "Public" (required for GitHub Pages)
5. Do NOT initialize with README (we already have files)
6. Click "Create repository"

### Step 2: Push Your Code to GitHub

Run these commands in your terminal from the project directory:

```bash
# Initialize git repository (if not already done)
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit: Teachable Machine Color Changer"

# Add your GitHub repository as remote (replace with your username and repo name)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. In the left sidebar, click "Pages"
4. Under "Source", select "Deploy from a branch"
5. Under "Branch", select "main" and folder "/ (root)"
6. Click "Save"

### Step 4: Access Your Website

After a few minutes, your website will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

You can find the exact URL in the "Pages" settings section.

## Browser Requirements

- Modern browser with WebRTC support (Chrome, Firefox, Safari, Edge)
- Camera permissions must be granted
- HTTPS connection (GitHub Pages provides this automatically)

## Model Information

- Model Type: Image Classification
- Classes: 3 (Class 1, Class 2, Class 3)
- Input Size: 224x224 pixels
- Framework: TensorFlow.js with Teachable Machine

## Files

- `index.html` - Main web application
- `model.json` - TensorFlow.js model architecture
- `weights.bin` - Model weights
- `metadata.json` - Model metadata and class labels

## Troubleshooting

**Camera not working:**
- Make sure you've granted camera permissions
- Try a different browser
- Check if another application is using the camera

**Model not loading:**
- Ensure all model files (model.json, weights.bin, metadata.json) are in the same directory as index.html
- Check browser console for errors (F12)

**Colors not changing:**
- Model needs at least 80% confidence to change colors
- Ensure good lighting conditions
- Make sure the objects/poses are similar to what you trained the model with

## License

MIT License - Feel free to use and modify as needed.
