# Checking downloads

Every release publishes a file called `SHA256SUMS.txt` next to the apps. It lists the SHA-256 checksum of each file in the release. Check a file against it before you run or install it, especially the Windows app, which is not code-signed.

A matching checksum proves the file is the one the release published and was not damaged or swapped on the way. It does not prove who made it, because the Windows app has no code-signing certificate.

## What the checksum file looks like

Each line is a checksum, two spaces and a file name:

```text
<64 hex characters>  CHERNOBYL-Setup.exe
<64 hex characters>  chernobyl-0.5.0-android.apk
<64 hex characters>  chernobyl-companion-0.5.0-windows-x64.exe
<64 hex characters>  chernobyl-kitkat-0.5.0-android4.4.apk
```

## Check a file on Windows

1. Download the file you want and `SHA256SUMS.txt` from the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest) into the same folder.
2. Open PowerShell in that folder.
3. Print the file's checksum:

   ```powershell
   Get-FileHash .\CHERNOBYL-Setup.exe -Algorithm SHA256
   ```

4. Print the line for that file from the checksum list:

   ```powershell
   Select-String CHERNOBYL-Setup.exe .\SHA256SUMS.txt
   ```

5. Compare the two values. PowerShell prints the hash in capitals and the file uses lower case; the letters and digits must be the same.

If they differ, delete the file and download it again. Do not run a file whose checksum does not match.

## Check files on Linux or macOS

Put the files and `SHA256SUMS.txt` in one folder and run:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Each file you downloaded should report `OK`.

## Check the Android app's signature

Both APKs are signed with the CHERNOBYL release key. The release notes give the certificate's SHA-256:

```text
c8cc22bdfb6c244447d2a5beb007f8fd6adcd20fb8632b0e5998c6b96ead7d36
```

If you have the Android SDK build tools, you can compare it with:

```bash
apksigner verify --print-certs chernobyl-0.5.0-android.apk
```

Look for the line `certificate SHA-256 digest` and check that it matches.

Updates must be signed with the same key. Android refuses to install an update signed with a different key over the installed app.

## Windows SmartScreen

Because the Windows app is not code-signed, Windows may show "Windows protected your PC" the first time you run it. This is expected. After you have checked the checksum:

1. Click **More info**.
2. Click **Run anyway**.

You can also right-click the file, choose **Properties**, tick **Unblock** and click **Apply** before you run it.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| The two values differ | The download was cut off, or the file is not the published one | Delete it and download again from the release page. Do not run it |
| `Select-String` prints nothing | The file name is different, for example `CHERNOBYL-Setup (1).exe` | Look in `SHA256SUMS.txt` for the original name |
| `Get-FileHash` says it cannot find the path | PowerShell is in another folder | Go to the download folder first: `cd $HOME\Downloads` |
| Windows still warns after the check | The warning is about the missing code signing, not about the checksum | **More info**, **Run anyway** |

## Next steps

- [Install CHERNOBYL on your PC](Install-the-companion)
- [Install the app](Install-the-app)
