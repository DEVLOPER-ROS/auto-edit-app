# Auto Video Editor

A desktop video editing application with AI-powered auto-editing capabilities, similar to CapCut's auto-editing features.

## Features

- **Auto-Editing Styles**:
  - Dynamic: Fast cuts with energetic pacing
  - Smooth: Gentle transitions and flowing edits
  - Highlight Reel: Extracts and combines the best moments

- **Smart Processing**:
  - Automatic video analysis
  - Intelligent cut detection
  - Audio enhancement
  - Transition effects
  - Customizable output duration

- **User-Friendly Interface**:
  - Drag & drop video files
  - Real-time progress tracking
  - Preview video information
  - One-click auto-editing

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the application:
```bash
npm start
```

For development with DevTools:
```bash
npm run dev
```

## Usage

1. Launch the application
2. Select or drag & drop a video file (MP4, AVI, MOV, MKV)
3. Choose your preferred editing style and options
4. Click "Start Auto-Editing"
5. Wait for processing to complete
6. Find your edited video in the output folder

## Technical Details

- Built with Electron for cross-platform desktop support
- Uses FFmpeg for video processing
- Supports common video formats
- Automatic output optimization

## Requirements

- Node.js 16 or higher
- FFmpeg (included via ffmpeg-static)
- 4GB+ RAM recommended for video processing

## Development

The application structure:
- `src/main.js` - Electron main process
- `src/video-processor.js` - Video processing logic
- `src/renderer/` - Frontend UI components

## Future Enhancements

- Beat synchronization with audio
- Custom music overlay
- Advanced transition effects
- Batch processing
- Export presets
- Timeline preview