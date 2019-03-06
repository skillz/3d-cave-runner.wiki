Before you attempt to build on Jenkins, be sure that your project will build on your local branch!  This will save you a lot of headache.

# Pitfalls on Jenkins builds
## iOS
### The app crashes on launch
This can be a couple things.  One is that there is an issue with the provisioning profiles, in which case you'll need to switch your local development branch to have the Developer profile settings.  If the app still crashes on launch after this, you will need to re-export the unity project to iOS 