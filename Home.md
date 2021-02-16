# Safety & Warnings

- Transmitic is an in-development alpha and not fully tested yet
- It is highly recommended to configure a firewall to control access
- Never share files with people you do not trust
- Never download files from people you do not trust
- People will see the full, absolute paths of files and folders you share
- There is NO file hashing for verification, just file size comparison
- A file download is complete once your local copy has a file size that is equal or greater to the size from the remote user
- If the remote user disconnects, your download will continue once they are online again
- If you start a download, then the remote user disconnects, then the remote shares a different file, _but with the same name_, your download will continue from that new file, and you'll have a corrupted/invalid file
- Even if a file has been downloaded, it will still be selectable for downloading, which will overwrite your existing copy

# Terminal Output

- Output will include useful errors if something isn't working
- Output will include looping errors if remote users are not online, and can be ignored
- Output will include debug information you can ignore