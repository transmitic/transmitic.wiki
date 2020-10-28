# How to Use

1. Extract release zip
1. It is highly recommended to put Transmitic in its own folder
1. Open terminal and change directory to folder containing Transmitic
1. *The current working directory is used. (Not the binary path)
1. Execute `transmitic.exe` once.
1. It will fail, but create the directory `transmitic_config`
1. Execute `transmitic.exe generate-keys "NAME_FOR_MY_KEY"`
  1. Change `NAME_FOR_MY_KEY` with your name or any name for your public/private keys.
  1. The public key file will be shared with others.
1. `NAME_FOR_MY_KEY_private_id.id` and `NAME_FOR_MY_KEY_id.id` will be generated
1. Copy `.id` files into `root\transmitic_config\my_config`
1. From this repo copy `config_sample.json` to `root\transmitic_config\my_config` and rename it to `config.json`

## Config Setup