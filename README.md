# UXTheme Patcher

UXTheme Patcher is a Windows customization utility that patches Windows theme-signature requirements, allowing Windows 10 and Windows 11 users to apply compatible third-party visual styles.

Compatibility depends on the Windows version, build, and update level. Read the instructions included with your package and confirm compatibility before making changes.

## Important security notice

UXTheme Patcher modifies certain protected Windows system files and related configuration settings to enable third-party themes. Because system-level modifications can resemble behaviors used by malicious software, some antivirus products or Microsoft Defender may flag the patcher or its components. A detection may be a false positive, but it must never be assumed to be one.

Please follow these precautions:

- Download the software only from the official UXTheme Patcher website or a release explicitly published by the project.
- Review the security alert and identify the exact file and detection name before taking action.
- Do not run a file if your security software identifies a credible threat or if you cannot verify its source and integrity.
- Do not disable Microsoft Defender, your antivirus, browser protection, or other security features simply to install or run the patcher.
- Create a restore point and back up important data before applying system modifications.
- If you are not comfortable modifying protected Windows files, do not use this application.

If you experience problems, visit the [Help & Support](https://uxthemepatcher.com/help/) page.

## Downloads

The project packages prepared for publication are:

| Package | Contents |
|---|---|
| `UXThemePatcher_installer.zip` | Windows 10 and Windows 11 installer archives (RAR format) |
| `uxthemepatcher_portable.zip` | Windows 10 and Windows 11 portable folders, including command scripts and supporting files |

**Publication note:** The ZIP packages have been supplied for this project, but they have not yet been attached to this GitHub repository or published as GitHub Release assets. Check the [Releases](https://github.com/skinpacks/UXTheme-Patcher/releases) page for published downloads.

## Troubleshooting

### Problem — My antivirus detects malware, a virus, spyware, or a Trojan

Some security products may flag UXTheme Patcher because it modifies protected Windows system files or system configuration. These behaviors can resemble techniques used by malware, which can result in a false-positive detection. However, a warning is not proof that a file is safe.

What to do:

1. Confirm that the download came from the official project website or a project-published release.
2. Open your antivirus or Windows Security protection history and check the exact file name, detection name, and action taken.
3. If the detection indicates a credible threat, or you cannot verify the file, do not run it.
4. If you believe the detection is incorrect, send the antivirus product name, detection details, and affected file information to the project through the [Help & Support](https://uxthemepatcher.com/help/) page so it can be investigated.
5. Do not bypass Chrome, Firefox, Windows, or antivirus security warnings unless the file's authenticity and integrity have been independently established.

### Problem — I cannot open or run the downloaded file

Windows security settings may block an installer or one of its components. The patcher may also require administrator privileges.

Try these checks:

1. Make sure the download completed and that you extracted the ZIP archive before opening its contents.
2. Check **Windows Security → Virus & threat protection → Protection history** to see whether a file was blocked or quarantined. Review the detection before taking any action.
3. Confirm that you are using the package intended for your Windows version and build.
4. If the application requires elevated permissions, use an administrator account and follow the package's instructions.
5. If the file remains blocked, do not disable security protection to force it to run. Contact [Help & Support](https://uxthemepatcher.com/help/).

The patcher may work with Windows theme-related components such as:

- `uxtheme.dll`
- `UXInit.dll`
- `themeui.dll`

The exact files affected can vary by Windows build and patcher version.

### Problem — The patcher runs, but nothing changes after restarting Windows

A Windows update, compatibility mismatch, or file-permission issue may prevent the required theme components from being changed.

Before trying again:

1. Confirm that the patcher supports your exact Windows version and build.
2. Restart Windows and check whether the intended third-party theme is installed and selected.
3. Check the patcher's messages or logs, if available, for errors.
4. Make sure you are using an administrator account if the instructions require it.
5. Avoid manually changing ownership or permissions of Windows system files unless you understand the consequences and are following trusted, version-appropriate guidance.

The theme-related files may be located in `C:\Windows\System32\`, including `uxtheme.dll`, `UXInit.dll`, and `themeui.dll`.

For background on Windows file ownership and permissions, see this [Windows file ownership tutorial](https://winaero.com/blog/how-to-take-ownership-and-get-full-access-to-files-and-folders-in-windows-10/). Incorrect permission changes can make Windows unstable; create a restore point first and seek experienced help if unsure.

### Problem — Windows displays a black screen or restarts after applying a theme

A third-party theme may be incompatible with your Windows build, graphics configuration, display resolution, or DPI scaling. Some themes may not be designed for high-resolution displays or scaling settings such as 200%.

If Windows is still accessible:

1. Switch back to a standard Windows theme.
2. Check that the theme supports your Windows version and display resolution.
3. Check whether the theme developer documents support for your DPI scaling setting.
4. Remove or stop using the incompatible theme and contact its developer for an updated version.

You can find themes with high-DPI support at [Virtual Customs](https://virtualcustoms.net/forumdisplay.php/1293-Moonnique-s-Ported-Themes).

If Windows is not accessible, use Windows Recovery Environment or Safe Mode where available. Do not continue applying themes until the underlying issue is resolved.

### Problem — My monitor remains black after uninstalling UXTheme Patcher

If the display remains black after uninstalling, Windows may not have restored correctly, or a theme or system configuration issue may remain.

Possible recovery steps:

1. Enter Windows Recovery Environment or Safe Mode if necessary.
2. If Windows is accessible, check Windows Power Options and temporarily turn off Fast Startup, then perform a full shutdown and start the computer again.
3. If the patcher provides a recovery or restore option, use it according to its instructions.
4. If Windows remains unusable, consider an appropriate Windows Recovery option or an in-place repair installation. Reinstalling Windows should be a last resort.

For additional community recovery guidance, see this [Windows black-screen recovery tutorial](https://www.tenforums.com/customization/76077-ultrauxthemepatcher-recover-black-grey-screen-windows-8-10-a.html).

Recovery steps can vary by Windows version and by the cause of the problem. If you are unsure, seek qualified technical assistance before changing system files.

### Problem — How can I completely undo the changes?

If Windows is accessible and you want to restore the original configuration:

1. Switch to a standard Windows theme.
2. Open **Settings → Apps → Installed apps** (the wording may vary by Windows version).
3. Find UXTheme Patcher and choose **Uninstall**, if it is listed.
4. Follow the uninstaller's instructions and use its restore option if provided.
5. Restart Windows.

The uninstaller may rely on backups created during installation to restore original system files. Make sure those backups are available and intact before proceeding. If backups are missing or damaged, Windows repair or recovery may be required.

### Problem — File Explorer folders will not open from the Start menu, or Save dialogs look broken

This may be caused by damaged Windows system files, an incompatible theme, or another system modification.

If Windows is accessible:

1. Switch to a standard Windows theme.
2. If the problem continues, uninstall the patcher and restore the original files using its supported recovery process.
3. Open **Command Prompt** or **Windows Terminal** as Administrator.
4. Run:

   ```cmd
   sfc /scannow
   ```

5. Wait for the scan to finish, follow the result message, and restart Windows.

If the problem persists, use Microsoft's supported DISM repair procedure for your Windows version before running System File Checker again. Do not delete or replace system files manually.

### Problem — File Explorer crashes or displays errors after a Windows update

A Windows update can change system components and theme resources. A theme or patcher version made for an older Windows build may no longer be compatible.

Try the following:

1. Switch to a standard Windows theme.
2. Check your current Windows version and build.
3. Confirm that the theme and UXTheme Patcher version support that build.
4. Ask the theme developer for an updated version if the theme is incompatible.
5. If the problem continues with the standard theme, troubleshoot Windows separately; the cause may not be the patcher.

Compatibility problems in a third-party theme generally need to be corrected by that theme's developer.

### Problem — SFC.exe reports modified or corrupted system files

System File Checker (SFC) compares protected Windows files with expected versions. Because UXTheme Patcher changes theme-related system files, SFC may report that some files differ from their original versions.

An SFC warning alone does not establish that the computer is infected, but it should not be ignored.

- If you want to return to completely original Windows system files, use the patcher's supported uninstall or recovery process and its original backups, if available.
- After restoring the original files, run `sfc /scannow` again and review the result.
- If SFC continues to report integrity problems, follow Microsoft's Windows repair guidance.

If you do not want to modify protected Windows system files, UXTheme Patcher is not suitable for your needs.

## Official website and support

- [UXTheme Patcher official website](https://uxthemepatcher.com/)
- [Help & Support](https://uxthemepatcher.com/help/)
- [GitHub Releases](https://github.com/skinpacks/UXTheme-Patcher/releases)

## Project status and verification

The supplied ZIP archives passed ZIP integrity checks. Their embedded installer RAR archives and executable files have not been independently unpacked, executed, or security-scanned. No application version number or security certification is asserted here. Check the release notes and package documentation for version-specific information.

## License and third-party components

A license for this repository and the downloadable application has not been specified in this README. Unless a separate license is added by the copyright owner, no permission to redistribute, modify, or commercially use the software should be inferred from its presence on GitHub.

Third-party components, trademarks, and copyrights remain the property of their respective owners. Any redistribution must comply with the applicable permissions and licenses.
