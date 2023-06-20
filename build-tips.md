# Openscape building tips
This is a collection of tips to help build a local copy of Openscape.

## Build without a development account
If you don't have an Apple Developer account and you want to build openscape, do the following:
* Open GuideDogs.xcworkspace in xcode.
* press command 1, to open the project navigator.
* scroll all the way to the top, to the guide dogs project.
* Navigate to the "signing and capabilities" tab by hitting the button with the same label.
* Choose whatever kind of build you want to make (debug is probably fine)
* Expand the first signing option, (E.G. signing, debug), and change the team to your personal account. Make sure that "automatically manage signing" is checked.
* Either expand and change any other signing settings for build types if you need to (E.G. for release as well), or move on to the next step.
* Find the remove buttons for any capabilities. Specifically ones for notifications, cloud sync and associated domains. These require entitlements granted by a paid dev account.

Once finished, you should be able to build the app, ready for development. Note that with the mentioned capabilities being disabled, the locally built Openscape won't support syncing markers via iCloud, opening links to markers (since it requires associated domains), or notifications.
Please consider contributing any changes you may make back to the project - join us on discord to discuss, comment in or create an issue for your proposed change and file a PR!

## Fixing archive builds for test flight
Xcode 14.3 apparently introduced a bug with cocopods and imbedding frameworks into an apps archive. You'll encounter this after running pod install, then choosing a build target and creating an archive.  
The solution (as found [here](https://stackoverflow.com/questions/75921899/run-custom-shell-script-cp-embed-pods-frameworks) and adapted for Openscape), is:
* Open up "apps/iOS/pods/Target Support files/Pods-Openscape/Pods-Openscape-frameworks.sh"
* On line 44, add "-f" after the readlink, so it reads
```
    source="$(readlink -f "${source}")"
```

Save the file and build your archive again. Remember that you need to make this change any time cocopods re-generates that script, or if you remove the pods directory and run pod install again.