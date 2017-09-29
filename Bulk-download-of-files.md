FaceBase is working on a bulk download client. In the mean time, the 'cURL' utility can be used with a little effort.

**Step 1:** Log in to the FaceBase site and get your credential cookie.

You can get your cookies with any browser, but here we give instructions in Google Chrome.

1. Using Chrome, go to www.facebase.org
2. Navigate to one of the FaceBase "Data Browser" pages
3. Log in
4. This will take you through the OAuth login flow and return to the www.facebase.org site
5. Open Chrome's "Developer Tools" (follow the menubar: View -> Developer -> Developer Tools)
6. In Developer Tools, find and copy the cookie
    1. open the Application tab
    2. expand Cookies
    3. click on "https://www.facebase.org" in the list
    4. find the "webauthn" row in the right hand pane
    5. copy the Value column for the "webauthn" cookie row
    6. for example, a cookie value might look like 'Byp9SWNA8eOMeUanOdhEksMs'

**Step 2:** Pass the cookie during your cURL request to access files.

Example of using cURL to download a file from the FaceBase object store using a cookie for authentication.

`curl -b 'webauthn=Byp9SWNA8eOMeUanOdhEksMs' 'https://www.facebase.org/hatrac/facebase/data/fb2/FB00000806.2/e11.5_mx_H3K27me3.N.tr_fastqc.zip' > 'e11.5_mx_H3K27me3.N.tr_fastqc.zip'`
