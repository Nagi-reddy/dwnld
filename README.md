# YouTube Video Downloader

A simple web application to download YouTube videos as MP4 files using Flask and yt-dlp.

## Features

- 🎥 Download YouTube videos as MP4
- 📱 Responsive web interface
- 🔍 Get video information before downloading
- ⚡ Fast and reliable downloads
- 🎨 Modern, beautiful UI

## Installation

1. Install Python dependencies:
```bash
pip install -r requirements.txt
```

2. Run the Flask application:
```bash
python app.py
```

3. Open your browser and go to: `http://localhost:5000`

## Usage

1. Paste a YouTube video URL in the input field
2. Click "Get Video Info" to see video details
3. Click "Download MP4" to download the video
4. The video will be saved in the `downloads` folder

## Requirements

- Python 3.7+
- Flask
- yt-dlp
- Internet connection

## Notes

- Downloads are saved in the `downloads` directory
- The application supports all standard YouTube URL formats
- Videos are downloaded in the best available quality
