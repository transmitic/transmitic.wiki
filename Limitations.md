# Limitations

There are some limitations of Transmitic that are important to note

- People will see the full, absolute paths of files and folders you share
- Even if a file has been downloaded, it will still be selectable for downloading
- There is NO file hashing for verification, just file size comparison
  - A file download is complete once your local copy has a file size that is equal to the size from the remote user
  - If you start a download, then the remote user disconnects, then the remote shares a different file, but with the same name and file size, your download will continue from that new file, and you'll have a corrupted file
