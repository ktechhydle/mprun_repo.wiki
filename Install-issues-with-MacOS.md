# Install related issues with MacOS

While dragging the `MPRUN` file to `Applications` in the installer, you may have noticed this error (or something similar):

***"MPRUN" is damaged and needs to be moved to trash***

This error is due to Codesigning and developer related issues. When you create a app with Mac, you have to get a developer signature/team ID. This costs up to $99 a month, and can make creating free apps challenging.

## Solution
[Simplified Technology](https://youtu.be/DgEA6qu4kYc?si=kt-435wL52OuO61f&t=8) on Youtube has a great video explaining how to fix this (plus it's 1 minute and 19 seconds long), but to simplify:

1. Open a new terminal window in your _Applications_ directory by right clicking the directory and clicking _New Terminal Tab_.
2. In terminal type this command:

`sudo spctl --master-disable`

It will prompt you for a password, just simply enter your computers password.

3. Then type:

`xattr -cr MPRUN.app`

4. Restart MPRUN by double clicking it, and this should solve your problem!