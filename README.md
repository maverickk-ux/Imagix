# Imagix
An AI based image classifier which gives you the perfect description and analysis of the uploaded image
# AI Image Classifier - Full Stack Application

A modern web application that uses AI to classify images with detailed explanations. Features a Java Spring Boot frontend with a Python Flask backend powered by TensorFlow's MobileNetV2.

## Architecture

- **Frontend**: Java Spring Boot with Thymeleaf templates
- **Backend**: Python Flask API with TensorFlow/Keras
- **Authentication**: JWT tokens
- **UI**: Modern, futuristic design with animations

## Features

- 🔐 Secure login system
- 🤖 AI-powered image classification using MobileNetV2
- 📊 Top 3 predictions with confidence percentages
- 📝 Detailed explanations for each classification
- 🎨 Modern, responsive UI with drag-and-drop
- 💾 Session management
- 🔄 Real-time image analysis

## Setup Instructions

### 1. Python Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run Flask server
python app.py
```

The Python backend will run on `http://localhost:5000`

### 2. Java Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Build and run Spring Boot application
mvn clean install
mvn spring-boot:run
```

The Java frontend will run on `http://localhost:8080`

## Project Structure

```
ai-image-classifier/
├── backend/
│   ├── app.py                 # Flask application
│   └── requirements.txt       # Python dependencies
├── frontend/
│   ├── src/main/java/com/aiclassifier/
│   │   ├── AiImageClassifierApplication.java
│   │   └── controller/
│   │       └── ImageClassifierController.java
│   ├── src/main/resources/
│   │   ├── templates/
│   │   │   ├── login.html     # Login page
│   │   │   └── dashboard.html # Main dashboard
│   │   └── application.properties
│   └── pom.xml               # Maven configuration
└── README.md
```

## Demo Credentials

Use these credentials to test the application:

- **Username**: `demo` | **Password**: `demo123`
- **Username**: `admin` | **Password**: `password123`
- **Username**: `user1` | **Password**: `mypassword`

## API Endpoints

### Authentication
- `POST /api/login` - User authentication
- Returns JWT token for subsequent requests

### Image Classification
- `POST /api/classify` - Classify uploaded image
- Requires Bearer token authentication
- Returns top 3 predictions with explanations

## How It Works

1. **Login**: User authenticates through Java frontend
2. **Image Upload**: User uploads image via drag-and-drop or file selection
3. **API Call**: Java backend forwards image to Python API
4. **AI Processing**: Python backend uses MobileNetV2 for classification
5. **Results**: Detailed predictions with explanations returned to user

## Features Explained

### AI Classification
- Uses TensorFlow's pre-trained MobileNetV2 model
- Processes images to 224x224 pixels for neural network input
- Returns confidence scores and detailed reasoning

### Security
- JWT-based authentication
- Session management
- CORS protection
- File type and size validation

### User Experience
- Modern, futuristic UI design
- Drag-and-drop image upload
- Real-time loading indicators
- Smooth animations and transitions
- Mobile-responsive design

## Customization

### Adding New Users
Edit the `users` dictionary in `app.py`:

```python
users = {
    "newuser": "newpassword",
    # Add more users here
}
```

### Modifying Classifications
Update `classification_descriptions` in `app.py` to add custom descriptions for specific image classes.

### UI Customization
Modify the CSS in `login.html` and `dashboard.html` to change the visual appearance.

## Troubleshooting

### Common Issues

1. **Port Conflicts**: Ensure ports 5000 and 8080 are available
2. **Model Loading**: First run may take time to download MobileNetV2 weights
3. **CORS Issues**: Verify Flask-CORS is properly configured
4. **File Upload**: Check file size limits in application.properties

### Dependencies

Make sure you have:
- Python 3.8+ with pip
- Java 11+ with Maven
- Sufficient disk space for TensorFlow models (~100MB)

## Performance Notes

- First prediction may be slower due to model initialization
- Subsequent predictions are faster with cached model
- Image preprocessing optimizes for MobileNetV2 requirements
- Session tokens expire after 24 hours

## Future Enhancements

- Database integration for user management
- Custom model training capabilities
- Batch image processing
- Advanced image preprocessing
- Export classification results
- Mobile app version

## Support

For issues or questions:
1. Check the console logs in both applications
2. Verify all dependencies are installed correctly
3. Ensure both servers are running simultaneously
4. Test with the provided demo credentials first
