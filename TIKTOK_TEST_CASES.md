- User is logged into TikTok account
- User is on upload screen
- Valid test video file "test_video.mp4" is available
- Prepared text file with exactly 2,200 characters ready to copy

## Test Steps
1. Tap "+" button to access upload screen
2. Tap "Upload" and select "test_video.mp4"
3. Tap "Next" after video preview loads
4. Tap in caption text field
5. Paste prepared text containing exactly 2,200 characters (includes letters, numbers, spaces, emojis, and punctuation)
6. Verify character counter shows "2200/2200"
7. Add 5 hashtags: #test #caption #maximum #boundary #validation
8. Tap "Post"

## Test Data
- File Name: test_video.mp4
- Format: MP4
- Size: 50MB
- Length: 30 seconds
- Resolution: 1080x1920
- Caption: [2,200 character text including: Lorem ipsum dolor sit amet, consectetur adipiscing elit... (continues for exactly 2,200 characters with spaces, emojis, and punctuation marks)]
- Character count: 2,200 (exact maximum)
- Hashtags: #test #caption #maximum #boundary #validation (5 hashtags)
- Privacy: Public

## Expected Result
- Caption field accepts all 2,200 characters
- Character counter displays "2200/2200"
- No error message appears
- "Post" button remains enabled
- Upload proceeds successfully
- Video posts with complete 2,200 character caption
- Full caption is visible on video (may require "see more" expansion)
- All hashtags are clickable and functional
- No characters are truncated
- Caption formatting (line breaks, emojis) is preserved

## Priority
Medium (important for content creators)

---

## Test Case ID
**TC_UPLOAD_006**

## Title
Verify system rejects video file exceeding maximum size of 287MB

## Requirement
File size must not exceed 287MB (File Size: Maximum 287MB)

## Test Type
Negative / Boundary Test

## Preconditions
- User is logged into TikTok account
- User has navigated to upload screen
- Test video file "oversized_300MB.mp4" (300MB) is available on device
- Device has internet connection

## Test Steps
1. Tap "+" button at bottom center of screen
2. Tap "Upload" button
3. Navigate to test files folder
4. Select "oversized_300MB.mp4" (300MB file)
5. Observe system response

## Test Data
- File Name: oversized_300MB.mp4
- Format: MP4
- Size: 300MB (exceeds limit by 13MB)
- Length: 310 seconds
- Resolution: 1080x1920
- Aspect Ratio: 9:16

## Expected Result
- System detects file size exceeds limit
- Error message displays: "File size exceeds maximum limit of 287MB. Please compress your video or select a shorter clip."
- Video does NOT load in preview window
- User cannot proceed to next step
- "Next" button is disabled or not visible
- User remains on file selection screen
- Option provided to select a different file
- No partial upload occurs

## Priority
High (prevents system overload and poor user experience)

---

## Test Case ID
**TC_UPLOAD_007**

## Title
Verify system rejects video shorter than minimum length of 3 seconds

## Requirement
Video length must be minimum 3 seconds (Video Length: Minimum 3 seconds)

## Test Type
Negative / Boundary Test

## Preconditions
- User is logged into TikTok account
- User is on upload screen
- Test video file "too_short_2sec.mp4" (2 seconds) is available on device

## Test Steps
1. Tap "+" button to access upload interface
2. Tap "Upload"
3. Select "too_short_2sec.mp4" from device storage
4. Observe if video loads in preview
5. If video loads, tap "Next"
6. If prompted, tap "Post"

## Test Data
- File Name: too_short_2sec.mp4
- Format: MP4
- Size: 3MB
- Length: 2.00 seconds (1 second below minimum)
- Resolution: 1080x1920
- Aspect Ratio: 9:16
- Frame Rate: 30 FPS

## Expected Result
- System detects video length is below minimum
- Error message displays: "Video must be at least 3 seconds long. Please select a longer video."
- Video may load in preview but shows duration "0:02"
- "Next" button is disabled or shows error when tapped
- User cannot proceed to posting
- Upload is blocked
- User must select a different, longer video
- No video is posted to profile or feed

## Priority
High (enforces platform content standards)

---

## Test Case ID
**TC_UPLOAD_008**

## Title
Verify system rejects video exceeding maximum length of 600 seconds

## Requirement
Video length must not exceed 600 seconds/10 minutes (Video Length: Maximum 600 seconds)

## Test Type
Negative / Boundary Test

## Preconditions
- User is logged into TikTok account
- User is on upload screen
- Test video file "too_long_720sec.mp4" (12 minutes/720 seconds) is available

## Test Steps
1. Tap "+" button to open upload screen
2. Tap "Upload" button
3. Select "too_long_720sec.mp4" from device files
4. Wait for system to analyze file
5. Observe system response

## Test Data
- File Name: too_long_720sec.mp4
- Format: MP4
- Size: 285MB
- Length: 720 seconds (12 minutes - exceeds limit by 120 seconds)
- Resolution: 1080x1920
- Aspect Ratio: 9:16

## Expected Result
- System detects video exceeds maximum length
- Error message displays: "Video length exceeds maximum of 10 minutes (600 seconds). Please trim your video or select a shorter clip."
- Preview may show video but indicates "12:00" duration with warning
- "Next" button is disabled or blocked
- User cannot proceed with upload
- Option to trim video may be offered (if feature available)
- User must select different video or edit current video
- No upload occurs

## Priority
High (enforces platform constraints)

---

## Test Case ID
**TC_UPLOAD_009**

## Title
Verify system rejects unsupported video format (MKV file)

## Requirement
System must only accept supported formats: MP4, MOV, MPEG, AVI, WebM (Supported Formats: MP4, MOV, MPEG, AVI, WebM)

## Test Type
Negative / Black Box Test

## Preconditions
- User is logged into TikTok account
- User has navigated to upload screen
- Test video file "test_video.mkv" (unsupported format) is available on device

## Test Steps
1. Tap "+" button at bottom center
2. Tap "Upload" to open file selector
3. Navigate to test files folder
4. Attempt to select "test_video.mkv"
5. Observe system behavior

## Test Data
- File Name: test_video.mkv
- Format: MKV (unsupported format)
- Size: 65MB
- Length: 45 seconds
- Resolution: 1080x1920
- Aspect Ratio: 9:16

## Expected Result
- File selector either:
  - Does NOT display .mkv files (filtered out), OR
  - Shows .mkv file but is grayed out/unselectable
- If file is selectable, system shows error: "Unsupported file format. Please upload MP4, MOV, MPEG, AVI, or WebM."
- Video does not load in preview
- User cannot proceed with upload
- Clear guidance provided on acceptable formats
