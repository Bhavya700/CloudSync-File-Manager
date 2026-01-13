# CloudSync File Manager 

![alt text](image.png)


## Overview
• Developed an automated file-sync system using Watchdog to monitor local folder changes and upload them to AWS
S3 bucket for near real-time cloud storage, and built a static S3-hosted dashboard that dynamically lists and serves files using JavaScript, providing seamless end-user access without any server infrastructure.

## Features
- **Automated File Uploads**: Detects new or modified files in the designated folder and uploads them to an S3 bucket.
- **Hosted Web Interface**: Displays uploaded files via an AWS S3-hosted website.
- **Task Scheduler Integration**: Runs automatically on system startup using Windows Task Scheduler.
- **Real-Time File Listing**: Webpage dynamically lists available files in the S3 bucket.

## Technologies Used
- **Python** (for file monitoring and uploading via `boto3`)
- **JavaScript** (to fetch and display file listings from S3)
- **AWS S3** (for file storage and website hosting)
- **HTML & CSS** (for the web interface)
- **Watchdog** (Python library for monitoring file changes)

## How It Works
1. **Monitor Folder Changes**
   - The `upload_monitor.py` script runs in the background and listens for file changes in the `CloudSync` directory.
2. **Upload to S3**
   - When a file is added or modified, the script uploads it to the configured AWS S3 bucket.
3. **Display on Webpage**
   - The hosted web interface retrieves the file list from the S3 bucket and displays them for users to access and download.
4. **Task Scheduler Automation**
   - The script is configured to start automatically on system boot using Windows Task Scheduler.

## Setup Instructions
### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/CloudSync.git
cd CloudSync
```

### 2. Configure Environment Variables
Create a `.env` file in the project directory with the following content:
```ini
AWS_ACCESS_KEY_ID=your_access_key_id
AWS_SECRET_ACCESS_KEY=your_secret_access_key
AWS_REGION=your_region
S3_BUCKET_NAME=your_bucket_name
WATCH_DIRECTORY=./monitored_files
```

### 3. Install Dependencies
```bash
pip install boto3 watchdog python-dotenv
```

### 4. Start the Monitor Script
```bash
python upload_monitor.py
```

### 5. Deploy Web Interface
1. Upload `index.html`, `script.js`, and `style.css` to your AWS S3 bucket.
2. Enable static website hosting in the S3 settings.

### 6. Automate with Task Scheduler (Windows)
1. Open Task Scheduler and create a new task.
2. Set the trigger to start at login.
3. Set the action to run `python upload_monitor.py`.


## Future Enhancements
- Implement user authentication for secure file access.
- Add support for multiple folders and buckets.
- Develop a desktop GUI for easier configuration.

## Contributing
Pull requests are welcome! Feel free to open an issue if you find a bug or have a feature request.

## License
MIT License. See `LICENSE` file for details.

