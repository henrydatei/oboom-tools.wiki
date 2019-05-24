**short explanation:** Displays details about your last uploads.

**When should I use it?:** If you want to check whether your remote-uploads are working correctly or if there are any problems.

**What it does:** For each upload in the queue the script will produce a different output depending on the _state_ of the upload.
- state complete: In this case the upload has successfully finished and the file can be found in your OBOOM account. The script will display the name and size of the file and the file-ID (an ID used for internal purposes)
- state pending or working: Your upload is starting in a few moments or its currently uploading. The script will display the start time, the speed and the loaded size (in Byte).
- state failed or retry: Something has gone wrong with your upload. The script will display the loaded size and the error and a (sometimes) helpful description of the error.