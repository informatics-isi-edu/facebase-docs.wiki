FaceBase is working on a bulk download client. In the mean time, the 'cURL'
utility can be used with a little effort.

1. Establish an authentication token
    - Follow [the instructions here](./Upload-Files#establish-an-authentication-ie-bearer-token)
2. Pass the cookie during your cURL request to access files.
    ```
    curl -b 'webauthn=<paste token text here>' 'https://www.facebase.org/.../filename.ext' > 'filename.ext'
    ```
