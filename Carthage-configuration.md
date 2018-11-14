#### 1. Install Carthage with Homebrew 
`$ brew update`

`$ brew install carthage`

#### 2. Inside your project "ios" folder create "Cartfile" with following content
```txt
github "pusher/push-notifications-swift"
```

Then run following command:

`$ carthage update`


#### 3. In the project navigator, select your project, and click on the Capabilities tab. Enable Push Notifications by turning the switch ON.
[[img/capabilities.png|Capabilities tab]]

#### 4. On your application target's Build Phases settings tab, click the + icon and choose New Run Script Phase. 
Create a Run Script in which you specify your shell (ex: /bin/sh), add the following contents to the script area below the shell:
```txt
/usr/local/bin/carthage copy-frameworks
```
a) Add the paths to the frameworks you want to use under “Input Files":
```txt
$(SRCROOT)/Carthage/Build/iOS/PushNotifications.framework
```
b) Add the paths to the copied frameworks to the “Output Files”:
```txt
$(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/PushNotifications.framework
```
[[img/build_phases.png|Build phases]]

#### 5. In Build Settings→Build Options→Always Embed Swift Standard Libraries set it to Yes.
[[img/build_settings.png|Build settings]]

#### 6. In General tab under "Linked Frameworks and Libraries" click + and add PushNotifications.framework 
[[img/libraries_and_frameworks.png|Libraries and frameworks]]