# Face Detection System - Web Interface

A modern web-based interface for your face detection and recognition system. This application provides real-time facial recognition with a beautiful, responsive web interface.

## Features

- 🎥 **Real-time Video Feed**: Live camera feed with face detection overlay
- 🔍 **Face Recognition**: Identifies verified users vs intruders
- 📊 **Status Monitoring**: Real-time status updates and confidence levels
- 📝 **System Logs**: Detailed logging of all detection events
- 🎨 **Modern UI**: Beautiful, responsive design with animations
- 📱 **Mobile Responsive**: Works on desktop, tablet, and mobile devices

## Prerequisites

Before running this application, make sure you have:

1. **Python 3.7+** installed on your system
2. **Webcam** connected and working
3. **Trained model files** in the correct locations:
   - `haarcascade_frontalface_default.xml` (HAAR cascade file)
   - `Kishore_model.yml` (Your trained face recognition model)

## Installation

1. **Clone or download** this project to your local machine

2. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Update file paths** in `app.py`:
   - Open `app.py` and modify these lines with your actual file paths:
   ```python
   HAAR_CASCADE_PATH = r'C:/Users/kisho/OneDrive/Desktop/face/haarcascade_frontalface_default.xml'
   MODEL_PATH = r'C:\Users\kisho\OneDrive\Desktop\face\Kishore_model.yml'
   INTRUDER_IMAGE_PATH = r'C:\Users\kisho\OneDrive\Desktop\face\intruder.jpg'
   ```

## Running the Application

1. **Start the Flask server**:
   ```bash
   python app.py
   ```

2. **Open your web browser** and navigate to:
   ```
   http://localhost:5000
   ```

3. **Click "Start Detection"** to begin face recognition monitoring

## Usage

### Starting Detection
- Click the **"Start Detection"** button to activate the camera and begin monitoring
- The system will automatically detect faces and classify them as verified users or intruders

### Monitoring Status
- **Current Status**: Shows the current detection status (Verified User, Intruder Detected, No Face Detected)
- **Confidence Level**: Displays the confidence percentage of the recognition
- **System Logs**: Real-time log of all detection events

### Stopping Detection
- Click the **"Stop Detection"** button to stop the camera and monitoring

## File Structure

```
intrudeFaceDetection/
├── app.py                 # Flask web application
├── Detect.py             # Original face detection script
├── requirements.txt      # Python dependencies
├── README.md            # This file
└── templates/
    └── index.html       # Web interface
```

## API Endpoints

The Flask application provides the following API endpoints:

- `GET /` - Main web interface
- `POST /start_detection` - Start face detection
- `POST /stop_detection` - Stop face detection
- `GET /get_status` - Get current detection status
- `GET /capture_frame` - Capture current video frame

## Troubleshooting

### Common Issues

1. **"Camera not available" error**:
   - Make sure your webcam is connected and not being used by another application
   - Try restarting the application

2. **"Trained model not found" error**:
   - Verify that your model files exist at the specified paths
   - Update the file paths in `app.py` to match your actual file locations

3. **Import errors**:
   - Make sure all dependencies are installed: `pip install -r requirements.txt`
   - For OpenCV issues, try: `pip install opencv-contrib-python`

4. **Permission denied for camera**:
   - Allow camera access in your browser
   - Make sure no other application is using the camera

### Performance Tips

- Close other applications using the camera
- Ensure good lighting for better face detection
- The system updates every second for optimal performance

## Security Features

- **Intruder Detection**: Automatically saves images of detected intruders
- **Real-time Monitoring**: Continuous surveillance with instant alerts
- **Confidence Scoring**: Provides confidence levels for recognition accuracy

## Browser Compatibility

This application works best with:
- Chrome (recommended)
- Firefox
- Safari
- Edge

## Development

To modify the application:

1. **Frontend**: Edit `templates/index.html` for UI changes
2. **Backend**: Modify `app.py` for server-side logic
3. **Detection Logic**: Update the detection functions in `app.py`

## License

This project is for educational and personal use. Make sure to comply with local privacy and surveillance laws when using this system.

## Support

If you encounter any issues:
1. Check the browser console for JavaScript errors
2. Review the Flask server logs for Python errors
3. Ensure all file paths are correct
4. Verify that all dependencies are properly installed #
