At this page you can find common errors raised by Parcks. Is your error not listed? Then feel free to open an issue.
## PackageInstallationFailureError
[[images/PackageInstallationFailureError.png|PackageInstallationFailure]]
### Possible causes
* The current user is not in the sudoers file. This is visible in at the first line after the prompt for the sudo password.

## NoInstallationFileProvidedError
[[images/NoInstallationFileProvidedError.png|NoInstallationFileProvidedError]]
This error will be thrown if there is no installation file provided to Parcks. Make sure you called Parcks with the `-i installation_file.parcks` option.

## InvalidInstallationFileExtensionError
[[images/InvalidInstallationFileExtensionError.png|InvalidInstallationFileExtensionError]]
Every parcks installation file requires the `*.parcks` extension. When this requirement is not met, this error will be thrown.
