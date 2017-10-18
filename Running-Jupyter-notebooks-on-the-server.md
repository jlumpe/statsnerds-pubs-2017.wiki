# Set up port forwarding on your SSH connection

In order to allow an internet connection between your computer an the server you need to forward one of the server's TCP ports through the SSH connection to the server. The command is:

```bash
ssh -L $LOCAL_PORT:localhost:$SERVER_PORT <user@host...>
```

Replace `$LOCAL_PORT` with the port you want to use on your local computer (jupyter notebook runs on 8888 by default, so pick something like 8899) and `$SERVER_PORT` with the port you want the Jupyter server program to listen on in the server machine. The server port needs to be free for the notebook to run, so don't pick the same number someone else is using. A random 4 or 5 digit number is probably fine. I'm using 51234.

Here is a script you can run on your local computer to do it for you. Replace the server port number before using.

```bash
#!/bin/bash

SERVER_PORT=00000  # Replace this
LOCAL_PORT=8899

# SSH into PUBS server
ssh -L $LOCAL_PORT:localhost:$SERVER_PORT buds@derisilab105.ucsf.edu
```

# Running the Jupyter notebook server

After SSH-ing into the server, you can run the script located at `/data/buds/statsnerds/scripts/run_notebook.sh`, passing in the server port you chose in the last step as the only argument. Example for the port I'm using:

```bash
/data/buds/statsnerds/scripts/run_notebook.sh 51234
```

This will start the server running in your terminal window. To prevent it from shutting down if you get disconnected you should use `hup`, `screen`, `tmux` or a similar utility.

# Connecting to the server from your browser

To connect just enter `localhost:8899` in your browser's address bar (replace 8899 with whatever local port you chose).

You will be asked for a security token, which can be found as the last part of a URL printed by the Jupyter server program in the last step. Example:

```
    Copy/paste this URL into your browser when you connect for the first time,
    to login with a token:
        http://localhost:51234/?token=6bde4b13582dd6772c5aef5b583299b93a078350f517ed
```

In this case the token to enter is `6bde4b13582dd6772c5aef5b583299b93a078350f517ed`.

You can also visit this address directly, but you'll have to replace the server port (51234 or whatever) with your local one (8899 or whatever).