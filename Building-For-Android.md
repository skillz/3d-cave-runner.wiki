# Troubleshooting

When building for Android, you may run into a problem where it is unable to find a file called "android-jsc-r224109.aar".  If this is observed, and you've already followed the steps for building the test app locally, then you can copy your "node_modules" directory and place it directly inside of the Android directory.  It will then be able to find the file it requires