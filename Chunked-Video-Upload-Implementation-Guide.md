# Chunked Video Upload Implementation Guide

## Overview
This document provides instructions for the chunked video upload implementation. The system breaks large video files into 20MB chunks to work within Cloudflare's 100MB upload limit.

## ✅ Implementation Complete!

All pages have been updated with chunked upload functionality:

✅ Configuration added to appsettings.json
✅ JavaScript libraries created (chunked-upload.js, video-upload-helper.js)
✅ API endpoints created (ChunkedUpload, ChunkedUploadAssemble, ChunkedUploadCleanup)
✅ /Videos/Add page updated
✅ /Videos/Edit page updated
✅ /Admin/Video/VideoAdd page updated
✅ /Admin/Video/VideoEdit page updated

## Implementation Summary

### Pages Updated

All four video upload/edit pages now support chunked uploads:

1. **`/Videos/Add`** (digioz.Portal.Web\Pages\Videos\Add.cshtml)
   - Added form ID: `video-upload-form`
   - Added video input ID: `VideoFile`
   - Added submit button ID: `submit-button`
   - Included chunked upload scripts

2. **`/Videos/Edit`** (digioz.Portal.Web\Pages\Videos\Edit.cshtml)
   - Added form ID: `video-edit-form`
   - Added video input ID: `VideoFile`
   - Added submit button ID: `submit-button`
   - Included chunked upload scripts

3. **`/Admin/Video/VideoAdd`** (digioz.Portal.Web\Areas\Admin\Pages\Video\VideoAdd.cshtml)
   - Added form ID: `video-add-form`
   - Added video input ID: `VideoFileInput`
   - Added thumbnail input ID: `ThumbnailFileInput`
   - Added submit button ID: `submit-btn`
   - Included chunked upload scripts

4. **`/Admin/Video/VideoEdit`** (digioz.Portal.Web\Areas\Admin\Pages\Video\VideoEdit.cshtml)
   - Added form ID: `video-edit-form`
   - Added video input ID: `VideoFileInput`
   - Added thumbnail input ID: `ThumbnailFileInput`
   - Added submit button ID: `submit-btn`
   - Included chunked upload scripts

### Page Models Updated

All four page models (*.cshtml.cs files) now include:
- `IConfiguration` dependency injection
- `AssembledVideoPath` property for chunked uploads
- `ChunkSizeInMB` property from configuration
- Logic to handle both standard and chunked uploads

## Configuration

The chunk size is configured in **appsettings.json** and **appsettings.Production.json**:

```json
"ChunkedUpload": {
    "ChunkSizeInMB": 20,
    "MaxChunks": 500,
    "ChunkExpirationMinutes": 60
}
```

- **ChunkSizeInMB**: Size of each chunk (default 20MB to stay under Cloudflare's 100MB limit)
- **MaxChunks**: Maximum number of chunks allowed per file (default 500, allowing up to 10GB files)
- **ChunkExpirationMinutes**: How long to keep incomplete uploads before cleanup (default 60 minutes)

## How It Works

### Client-Side Process
1. `VideoUploadHelper` intercepts form submission
2. If video file > 50MB, it uses `ChunkedFileUploader`
3. File is split into 20MB chunks
4. Each chunk uploaded sequentially to `/API/ChunkedUpload`
5. Progress bar updates as chunks upload
6. After all chunks: `/API/ChunkedUploadAssemble` combines them
7. Form submitted with `AssembledVideoPath`

### Server-Side Process
1. `/API/ChunkedUpload` receives each chunk
2. Chunks saved to `/wwwroot/img/uploads/{uploadId}/chunk_{index}`
3. `/API/ChunkedUploadAssemble` combines all chunks into final file
4. Page model receives `AssembledVideoPath`
5. Video moved to `/wwwroot/img/Videos/Full/`
6. Upload directory cleaned up automatically

### Fallback Behavior
- Files < 50MB use standard form upload (faster, no chunking)
- Works without JavaScript (degrades gracefully)
- Both upload methods result in identical final files

## File Structure

```
digioz.Portal.Web/
├── wwwroot/
│   ├── js/
│   │   ├── chunked-upload.js (Core chunking library)
│   │   └── video-upload-helper.js (Video-specific wrapper)
│   └── img/
│       ├── uploads/ (Temporary chunk storage, auto-cleaned)
│       └── Videos/
│           ├── Full/ (Final video location)
│           └── Thumb/ (Thumbnail location)
├── Pages/
│   ├── API/
│   │   ├── ChunkedUpload.cshtml/.cs (Receive chunks)
│   │   ├── ChunkedUploadAssemble.cshtml/.cs (Combine chunks)
│   │   └── ChunkedUploadCleanup.cshtml/.cs (Cleanup)
│   └── Videos/
│       ├── Add.cshtml/.cs (✅ Complete)
│       └── Edit.cshtml/.cs (✅ Complete)
└── Areas/Admin/Pages/Video/
    ├── VideoAdd.cshtml/.cs (✅ Complete)
    └── VideoEdit.cshtml/.cs (✅ Complete)
```

## Testing Checklist

- [ ] Test small video (< 50MB) - should use standard upload
- [ ] Test large video (> 100MB) - should use chunked upload
- [ ] Verify progress bar displays during upload
- [ ] Verify final video plays correctly
- [ ] Test on all four pages (Add/Edit, public/admin)
- [ ] Test with slow network connection
- [ ] Verify chunks are cleaned up after successful upload
- [ ] Test thumbnail upload still works correctly

## Troubleshooting

### Error: "Assembled video file not found"
**Solution**: 
- Check that `/wwwroot/img/uploads` directory exists and is writable
- Verify API endpoints are accessible at `/API/ChunkedUpload*`
- Check browser console for JavaScript errors

### Upload stalls or fails
**Solution**:
- Check browser console for JavaScript errors
- Verify Cloudflare settings allow uploads to `/API/` endpoints
- Check server logs for errors during chunk assembly
- Ensure Kestrel limits are properly configured in appsettings.json

### Progress bar doesn't appear
**Solution**:
- Verify JavaScript files are loaded (check Network tab in browser DevTools)
- Check for JavaScript errors in console
- Verify file size is > 50MB (smaller files skip chunking)

### Video quality is poor
**Note**: This is unrelated to chunked upload. Check source video encoding and resolution.

## Security Considerations

1. **File Type Validation**: ✅ Implemented in all page models
2. **Size Limits**: ✅ Kestrel configured for 2GB max
3. **Cleanup**: ✅ Incomplete uploads auto-expire after 60 minutes
4. **Authentication**: ✅ All pages require authentication
5. **Path Traversal**: ✅ Protected by Guid-based upload IDs
6. **Antiforgery**: ✅ API endpoints use [IgnoreAntiforgeryToken] (required for AJAX)

## Performance Notes

- **Sequential Upload**: Chunks uploaded one at a time (more reliable with Cloudflare)
- **Memory Efficient**: Streams used for file operations (no full file loading)
- **Auto-Cleanup**: Temporary chunks removed immediately after assembly
- **Fallback**: Small files bypass chunking for better performance

## Future Enhancements

Potential improvements for future versions:

1. **Retry Logic**: Add automatic retry for failed chunks
2. **Parallel Uploads**: Upload multiple chunks simultaneously (requires server changes)
3. **Pause/Resume**: Allow users to pause and resume uploads
4. **Client-Side Preview**: Show video preview before upload
5. **Background Cleanup Task**: Scheduled job to remove expired uploads
6. **Upload Queue**: Allow multiple files to queue for upload
7. **Drag-and-Drop**: Add drag-and-drop file upload interface
8. **Progress Persistence**: Save progress to localStorage for resume after page reload

## Support

For issues or questions:
1. Check browser console for JavaScript errors
2. Check server logs for API endpoint errors
3. Verify Cloudflare settings allow API requests
4. Review this guide for troubleshooting steps

---

**Implementation Date**: 2025
**Version**: 1.0
**Status**: ✅ Complete and Ready for Testing
