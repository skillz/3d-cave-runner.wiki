# Troubleshooting
## android-jsc
When building for the Android studio project, you may run into this:

`Failed to resolve: org.webkit:android-jsc:r224109`

This happens because it's unable to locate a file called "android-jsc-r224109.aar/.jar, and it attempted to search in various directories for it.  If this is observed, and you've already followed the steps for building the nightly test app locally, then you can copy your "node_modules" directory and place it directly inside of the Android directory.  It will then be able to find the file it requires.

## invalid Snapshot

If you attempt to build and it's unable to locate a file in the snapshot, you can do one of two things.

If you have a local version of the SDK, you can change the build settings of the app to build the `localSDKDebug` variant.  Assuming your SDK compiles, this issue will be resolved.

You can also adjust the Snapshot version in the app Build.Gradle. What you will need to do is go onto nexus.skillz.com, click `Repositories` on the left, and towards the bottom you will find `Snapshots`. Here, locate the snapshot version the build.gradle is currently trying to load, and confirm the filepath the project is trying to search is indeed deprived of the necessary file.  After this, what you'll need to do is find a snapshot version which _does_ have the file in the correct location, and change the snapshot version to that.