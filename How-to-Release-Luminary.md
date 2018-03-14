# Register your app on iTunes Connect

All the steps are the same as [flutter.io ios release](https://flutter.io/ios-release/), the difference between littlelights.ai and the reference doc will be written below:

## Register a Bundle ID
You can skip this step and use ai.littlelights.luminary
## Create an application record on iTunes Connect
You shouldn't need this step, unless you are releasing a new application. if so, need to contact @xyy for admin access on [iTunes connect](https://itunesconnect.apple.com/).
## Review Xcode project settings
Remember to login in use xyy@littlelights.ai and automatic update signature.
## Add an App Icon 
You can use [makeappicon](https://makeappicon.com/) to generate different icons
## Create a build archive
1. In Xcode, open Runner.xcworkspace in your app’s ios folder.
1. Select Product > Scheme > Runner.
1. Select Product > Destination > Generic iOS Device.
1. Select Product > Archive to produce a build archive.
1. Click the Validate… button. If any issues are reported, address them and produce another build. You can reuse the same build ID until you upload an archive.

### Troubleshoot
If you saw error "Yuanyuan Xu" has one iOS distribution certificate but its private key is not installed."
This means you need to generate iOS distribution certificate.
1. Go to [developer.apple.com/account/](developer.apple.com/account/)
1. Login with xyy@littlelights.ai
1. Choose "Certificates, Identifiers & Profiles"
1. Go to left panel, Certificates > All, click "+" on the right
1. Choose Development > iOS App development, Production > App Store and Ad Hoc, if maximum number of certificate reached, contact @xyy
1. Certificate generated, double click to add it in your Keychain

1. We also need to create Certificate Signing Request, follow this [video](https://www.youtube.com/watch?v=HlRI30F6-Ek).

## Release ipa to testflight
1. Xcode > Product > archive > export > app store > uncheck "include bitcode for iOS content" & "Upload you app's sysmbols..." > Automatic manage signing > Export to local.
1. Xcode > Open Developer Tool > Application Loader > Choose where you store ipa > next
1. [iTunes Connect](https://itunesconnect.apple.com) > testflight > build