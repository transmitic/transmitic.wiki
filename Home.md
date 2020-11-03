# Warnings

- The following sections contain `Warnings & Functionality Notes` parts. Please read these to understand the current limitations.
- **It is highly recommended to configure a firewall to control access**

# How to Setup

1. Extract release zip
1. It is highly recommended to put Transmitic in its own folder
1. Open terminal and change directory to folder containing Transmitic
1. *The current working directory is used. (Not the binary path)
1. Execute `transmitic.exe` once.
1. _If you get a DLL error, install https://www.microsoft.com/en-us/download/details.aspx?id=52685_
1. Transmitic will fail, but it will automatically create the directory `transmitic_config`
1. Execute `transmitic.exe generate-keys "NAME_FOR_MY_KEY"`
  1. Change `NAME_FOR_MY_KEY` with your name or any name for your public/private keys
  1. The public key file will be shared with others.
  1. It's just for the filename, so you can manually change it later.
1. `NAME_FOR_MY_KEY_private_id.id` and `NAME_FOR_MY_KEY_id.id` will be generated
1. Copy `.id` files into `root\transmitic_config\my_config`
1. From this repo copy `config_sample.json` to `root\transmitic_config\my_config` and rename it to `config.json`
1. In `config.json` follow the following `config` steps:
1. `config`: Update `my_private_id_file_name` to the file name of your private id file
1. `config`: Update `server_port` to the port you want others to connect to
1. `config`: Update `server_visibility` to `local` if you only want to use Transmitic on your local network, or `internet` if you want to expose it to the world.
1. Get public id files from other users and copy them into `root\transmitic_config\users_public_ids`
1. `config`: Update the `trusted_users_public_ids` dictionaries for each user
1. `config`: Update `shared_files` with your files and folders that you want to share, and who you want to share them with, using their `display_name`
1. _Warning: ^ Users will see the full, absolute paths of files and folders you share_
1. Start Transmitic `root\transmitic.exe`
1. _Your sharing if off by default_
1. Stop Transmitic by stopping it on the terminal
1. **It is highly recommended to configure a firewall to control access**

## How to Use

### Download Files from Users

#### Warnings & Functionality Notes

- **NEVER connect with users you do not trust**
- _Warning: There is NO file hashing for verification, just file size comparison_
- A file download is complete once your local copy has a file size that is equal or greater to the size from the remote user
- If the remote user disconnects, your download will continue once they are online again
- The current file name is saved locally then requested from the remote user once they are back online
- If you start a download, then the remote user disconnects, then the remote shares a different file (but with the same name), your download will continue from that new file, and you'll have a corrupted file
- Even if a file has been downloaded, it will still be selectable for downloading, which will overwrite your existing copy

#### Steps

1. Click the `Shared With Me` tab
1. Click `Refresh` button
1. Select files to download
1. Click `Download selected` button
1. Click `Downloads` tab to see download progress
1. Files are saved in `root\downloads\`

To Stop Downloading a file:

1. Stop Transmitic
1. Edit `root\transmitic_config\download_queue_USER_NAME.txt` to remove the file(s)
1. Start Transmitic

### Sharing Files with Others

#### Warnings & Functionality Notes

- **NEVER connect with users you do not trust**
- **It is highly recommended to configure a firewall to control access**
- _Warning: Users will see the full, absolute paths of files and folders you share_

#### Steps

1. Set files in `config.json`
1. Check `server_visibility` in `config.json`
1. Click `My Sharing` tab
1. Click `Start Sharing`
1. Click `Downloads` tab to see files being downloaded from you
1. To stop sharing, quit Transmitic

To Stop Sharing a file:

1. Stop Transmitic
1. Edit `root\transmitic_config\config.json` to remove a user from your file
1. Start Transmitic

### Terminal Output

- Output will include useful errors if something isn't working
- Output will include looping errors if remote users are not online, and can be ignored
- Output will include debug information you can ignore