# SwiftDeviceInfo: Validation guide

## First checks

Exercise known and unknown identifiers and verify fallbacks for unavailable symbols per host target.

- Use the repository's existing build instructions or CI entry point; do not invent a launch or test command.

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
