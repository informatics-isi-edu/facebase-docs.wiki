## DERIVA client tools

The DERIVA client tools are used for authenticating to the FaceBase server,
bulk uploading of data, and bulk downloading of data. We provide both graphical
desktop clients and command-line interface clients.

- DERIVA Client Tools (Windows or macOS)
    - DERIVA-Auth: a desktop client for establishing an authentication token.
    - DERIVA-Upload: a desktop client for uploading data files.
- DERIVA Python command-line clients (Python 3.x)
    - deriva-upload-cli: a command-line utility for uploading data files.
    - deriva-download-cli: a command-line utility for downloading data files.

#### Which client to install and use?

- If you are submitting data to FaceBase, and your files are accessible to your desktop computer:
    - Install DERIVA Client Tools on your desktop computer
- If you are submitting data to FaceBase, and your files are on a server/cluster/remote computer:
    - Install DERIVA Client Tools on your desktop computer
    - _And_ install DERIVA Python (deriva-py) on the server/cluster/remote computer

## Installing DERIVA Client Tools (Desktop clients)

The DERIVA-Upload and DERIVA-Auth clients are packaged as apps for Mac and Windows computers.

#### System Requirements
- macOS, or
- Windows

#### Installation steps
1. Go to the [Deriva Client Tools Releases](https://github.com/informatics-isi-edu/deriva-client-bundle/releases) page.
2. Download the appropriate file for your Operating System.
3. Run the installer.

## Installing DERIVA Python (CLI utilities)

The `deriva-upload-cli` and `deriva-download-cli` and the `deriva` APIs are installed from their Python software package.

#### System Requirements
- [Python 3.x](https://www.python.org/downloads/), which is usually installed by default on macOS or Linux based systems;
- [Python virtual environment](https://docs.python.org/3/tutorial/venv.html) (recommended but not required).

#### Installation steps
1. If you are using a [Python virtual environment](https://docs.python.org/3/tutorial/venv.html),
    activate it now. Here we assume you have created a virtual environment named
    `deriva-env`. You can install deriva without using a virtual environment.
    ```
    $ source deriva-env/bin/activate
    ```
3. Install `deriva` using the Python `pip` utility.
    ```
    (deriva-env) $ pip install deriva
    ```

## Authentication Tokens

The `deriva-upload-cli` and `deriva-download-cli` utilities _require_ an
authentication token, so you _must_ be able to install and run the desktop
DERIVA-Auth utility on a Windows or macOS desktop even if you plan to
upload/download data files using the CLI from another server. The CLI can be
run remotely from the DERIVA-Auth.

Most likely if you are transferring large files to/from a cluster, you will run
DERIVA-Auth on your local desktop to establish and maintain the authentication
token, while you run the `deriva-upload-cli` or `deriva-download-cli` from your
cluster just passing it the authentication token that you established with
DERIVA-Auth as a parameter when you invoke the CLI.

### DO NOT SHARE YOUR TOKEN

The authentication token is equivalent to a short-term, temporary password, in
simple terms. Treat it as you would your FaceBase username and password.
- Do not share it with anyone.
- Do not copy and paste it into an email.

### Authentication Token Lifetime

The authentication token will **expire in 30 minutes** by default. However, the
DERIVA-Auth client will refresh the token so long as you leave the DERIVA-Auth
client open and running on your desktop.

For long transfers, keep the authentication agent running on your local
system while the remote transfer is in progress. If you close the DERIVA-Auth
client, any ongoing transfers (past the 30 minute limit) will fail and report
'not authorized' errors.

### Establish an Authentication Token

[[images/deriva-clients-auth-tok.jpeg]]

1. Open the DERIVA-Auth application
2. First time use:
    - In the "Server:" input box enter `www.facebase.org`
    - Click Add
3. Subsequent use:
    - Ensure that the "Server:" field indicates `www.facebase.org`
    - Click Login
3. Follow the prompts in the main panel to login
4. Copy the "bearer" token:
    - Click "Show Token"
    - Click "Show Details..."
    - Copy the token
    - Click "Close"

If there are any errors, they should be reported in the status panel beneath the
file listing panel.

### Terminate an Authentication Token

When you are finished using the authentication token, click "Logout" and exit
the application. When you do this, the token will be invalidated immediately.
