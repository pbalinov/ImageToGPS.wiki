### How It Works

1. **Import your photos** using either method:
   - **Load Files:** Click the **Load Files** button to choose image files (`.heic`, `.jpg`, `.png`, etc.) directly from your Mac's file system.
   - **Load from Library:** Click the **Load from Library** button to browse and select images directly from your macOS Photos library.
2. **Coordinate Extraction:** The app processes the images concurrently in the background, reading the GPS EXIF metadata (`kCGImagePropertyGPSDictionary`) and generating thumbnails.
3. **View Coordinates:** Formatted coordinates are displayed in the table (for example: `37.77490° N, 122.41940° W`). If an image contains no location metadata, it will indicate that no GPS data is available.
4. **Copy Coordinates:** Click the copy icon next to any valid coordinates, or right-click the row and select **Copy Coordinates** to copy them to your clipboard.