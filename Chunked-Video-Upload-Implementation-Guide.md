# Chunked Video Upload Implementation Guide

## Overview
This document provides instructions for completing the chunked video upload implementation for the remaining admin pages. The system breaks large video files into 20MB chunks to work within Cloudflare's 100MB upload limit.

## Already Completed
✅ Configuration added to appsettings.json
✅ JavaScript libraries created (chunked-upload.js, video-upload-helper.js)
✅ API endpoints created (ChunkedUpload, ChunkedUploadAssemble, ChunkedUploadCleanup)
✅ /Videos/Add page updated
✅ /Videos/Edit page updated

## Remaining Pages to Update

### 1. /Admin/Video/VideoAdd.cshtml

**File: digioz.Portal.Web\Areas\Admin\Pages\Video\VideoAdd.cshtml**

Add these changes:

1. Add `id="video-add-form"` to the form tag
2. Add `id="VideoFileInput"` to the video file input
3. Add `id="ThumbnailFileInput"` to the thumbnail file input
4. Add `id="submit-btn"` to the submit button
5. Add this section at the end before `</div>`:

```razor
@section Scripts {
    <script src="~/js/chunked-upload.js"></script>
    <script src="~/js/video-upload-helper.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const chunkSizeInMB = @Model.ChunkSizeInMB;
            
            new VideoUploadHelper({
                formId: 'video-add-form',
                videoInputId: 'VideoFileInput',
                thumbnailInputId: 'ThumbnailFileInput',
                submitButtonId: 'submit-btn',
                chunkSizeInMB: chunkSizeInMB
            });
        });
    </script>
}
```

**File: digioz.Portal.Web\Areas\Admin\Pages\Video\VideoAdd.cshtml.cs**

Add these changes:

1. Add IConfiguration to constructor:
```csharp
private readonly IConfiguration _configuration;

public VideoAddModel(IVideoService videoService, IVideoAlbumService albumService, IUserHelper userHelper, IWebHostEnvironment env, IConfiguration configuration)
{
    // ... existing assignments ...
    _configuration = configuration;
}
```

2. Add properties:
```csharp
[BindProperty] public string? AssembledVideoPath { get; set; }
public int ChunkSizeInMB { get; private set; }
```

3. In OnGet method, add:
```csharp
ChunkSizeInMB = _configuration.GetValue<int>("ChunkedUpload:ChunkSizeInMB", 20);
```

4. In OnPostAsync, after video validation, replace the video save logic with:

```csharp
// Save video
string videoPath;
if (!string.IsNullOrEmpty(AssembledVideoPath))
{
    // Move assembled video from chunks
    var assembledPath = Path.Combine(webroot, "img", AssembledVideoPath.Replace("/", Path.DirectorySeparatorChar.ToString()));
    if (System.IO.File.Exists(assembledPath))
    {
        System.IO.File.Move(assembledPath, fullPath);
        
        // Cleanup upload directory
        var uploadDir = Path.GetDirectoryName(assembledPath);
        if (Directory.Exists(uploadDir))
        {
            try { Directory.Delete(uploadDir, true); } catch { }
        }
    }
}
else
{
    // Standard upload
    using (var fs = System.IO.File.Create(fullPath))
    {
        await VideoFile.CopyToAsync(fs);
    }
}
```

### 2. /Admin/Video/VideoEdit.cshtml

**File: digioz.Portal.Web\Areas\Admin\Pages\Video\VideoEdit.cshtml**

Add these changes:

1. Add `id="video-edit-form"` to the form tag
2. Add `id="VideoFileInput"` to the NewVideo file input (asp-for="NewVideo")
3. Add `id="ThumbnailFileInput"` to the NewThumbnail file input (asp-for="NewThumbnail")
4. Add `id="submit-btn"` to the submit button
5. Add scripts section at the end:

```razor
@section Scripts {
    <script src="~/js/chunked-upload.js"></script>
    <script src="~/js/video-upload-helper.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const chunkSizeInMB = @Model.ChunkSizeInMB;
            
            new VideoUploadHelper({
                formId: 'video-edit-form',
                videoInputId: 'VideoFileInput',
                thumbnailInputId: 'ThumbnailFileInput',
                submitButtonId: 'submit-btn',
                chunkSizeInMB: chunkSizeInMB
            });
        });
    </script>
}
```

**File: digioz.Portal.Web\Areas\Admin\Pages\Video\VideoEdit.cshtml.cs**

Add these changes:

1. Add IConfiguration to constructor:
```csharp
private readonly IConfiguration _configuration;

public VideoEditModel(IVideoService videoService, IVideoAlbumService albumService, IUserHelper userHelper, IWebHostEnvironment env, IConfiguration configuration)
{
    // ... existing assignments ...
    _configuration = configuration;
}
```

2. Add properties:
```csharp
[BindProperty] public string? AssembledVideoPath { get; set; }
public int ChunkSizeInMB { get; private set; }
```

3. In OnGet method, add:
```csharp
ChunkSizeInMB = _configuration.GetValue<int>("ChunkedUpload:ChunkSizeInMB", 20);
```

4. In OnPostAsync, find the video replacement section and update it:

```csharp
if (NewVideo != null && NewVideo.Length > 0)
{
    // ... existing validation code ...
    
    // Save new video - standard upload
    using (var fs = System.IO.File.Create(fullPath))
    {
        await NewVideo.CopyToAsync(fs);
    }
    existing.Filename = newVid;
}
else if (!string.IsNullOrEmpty(AssembledVideoPath))
{
    // Video was uploaded via chunked upload
    var assembledPath = Path.Combine(webroot, "img", AssembledVideoPath.Replace("/", Path.DirectorySeparatorChar.ToString()));
    
    if (System.IO.File.Exists(assembledPath))
    {
        var ext = Path.GetExtension(assembledPath);
        var newVid = Guid.NewGuid().ToString("N") + ext;
        var fullPath = Path.Combine(fullDir, newVid);
        
        TryDeleteFileIfExists(Path.Combine(fullDir, existing.Filename ?? string.Empty));
        
        System.IO.File.Move(assembledPath, fullPath);
        
        // Cleanup upload directory
        var uploadDir = Path.GetDirectoryName(assembledPath);
        if (Directory.Exists(uploadDir))
        {
            try { Directory.Delete(uploadDir, true); } catch { }
        }
        
        existing.Filename = newVid;
    }
}
```

## Configuration

The chunk size is configured in **appsettings.json**:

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

1. **Client-Side**: 
   - `VideoUploadHelper` intercepts form submission
   - If video file > 50MB, it uses `ChunkedFileUploader`
   - File is split into chunks and uploaded sequentially
   - Progress is displayed to user
   - After all chunks upload, assembly is requested

2. **Server-Side**:
   - `/API/ChunkedUpload` receives each chunk and saves to `/wwwroot/img/uploads/{uploadId}/chunk_{index}`
   - `/API/ChunkedUploadAssemble` combines all chunks into final file
   - Page model receives `AssembledVideoPath` and moves file to final location
   - Upload directory is cleaned up

3. **Fallback**:
   - Files under 50MB use standard form upload
   - No JavaScript required for basic functionality

## Testing

1. Test with small video (< 50MB) - should use standard upload
2. Test with large video (> 100MB) - should use chunked upload
3. Verify progress bar displays during upload
4. Verify final video plays correctly
5. Test canceling upload mid-way
6. Test with slow network connection

## Troubleshooting

**Error: "Assembled video file not found"**
- Check that `/wwwroot/img/uploads` directory exists and is writable
- Verify API endpoints are accessible at `/API/ChunkedUpload*`

**Upload stalls or fails**
- Check browser console for JavaScript errors
- Verify Cloudflare settings allow uploads to `/API/` endpoints
- Check server logs for errors during chunk assembly

**Video plays but quality is poor**
- This is unrelated to chunked upload
- Check video encoding and resolution

## Security Considerations

1. **File Type Validation**: Already implemented in page models
2. **Size Limits**: Kestrel configured for 2GB max
3. **Cleanup**: Incomplete uploads expire after 60 minutes
4. **Authentication**: Pages require authentication (already implemented)

## Future Enhancements

1. Add retry logic for failed chunks
2. Implement parallel chunk uploads (requires server-side changes)
3. Add client-side video preview before upload
4. Implement pause/resume functionality
5. Add automatic cleanup task for expired uploads
