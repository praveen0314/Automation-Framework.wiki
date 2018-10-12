
iOS SetUp and Configuration details

xcodebuild -project WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination 'id=eb4e2da5e7d7c255e34c28df5b895b6bbd107442' test

appium -U eb4e2da5e7d7c255e34c28df5b895b6bbd107442 --session-override --app /Users/praveen.kumar/Downloads/Mobile/iOS/IPA/IPA-765/PayloadProd/Visible.app --full-reset --automation-name XCUITest

Command to extract simulator list in xcode - xcrun instruments -s devices

Command to install Appium - npm install -g appium@1.7.1 
If you are getting any issue to install by above command. Use the below one
Sudo npm install -g appium@1.7.1 -unsafe-perm=true -allow-root

/usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent

mkdir -p /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/Resources/WebDriverAgent.bundle


xcodebuild build-for-testing test-without-building -project /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination id=eb4e2da5e7d7c255e34c28df5b895b6bbd107442 -configuration Debug -xcconfig /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/myconfig.xcconfig




Vishakha-IPhone (11.4.1) [27bef2dfc7a548065d848aba133087b07621aaa3]

Akash - iPhone (11.4.1) [eb4e2da5e7d7c255e34c28df5b895b6bbd107442]


Hituj - iPhone (11.1) [80269375871f71494396824911d2c801bb47fd0e]


appium -U 27bef2dfc7a548065d848aba133087b07621aaa3 --session-override --app /Users/praveen.kumar/Downloads/Mobile/iOS/IPA/IPA-626/PayloadProd/Visible.app --full-reset --automation-name XCUITest

appium -U 27bef2dfc7a548065d848aba133087b07621aaa3 --session-override --app /Users/praveen.kumar/Downloads/Mobile/iOS/IPA/IPA-708/PayloadTest/Visible.app --full-reset --automation-name XCUITest

																	/Users/praveen.kumar/Downloads/Mobile/iOS/IPA/IPA-708/PayloadTest/Visible.app

appium -U 27bef2dfc7a548065d848aba133087b07621aaa3 --session-override --app /Users/praveen.kumar/Downloads/IPA/IPA-626/PayloadProd/Visible.app --full-reset --automation-name XCUITest

27bef2dfc7a548065d848aba133087b07621aaa3

xcodebuild build-for-testing test-without-building -project /Users/praveen.kumar/Documents/appium-1.7.1/node_modules/appium-xcuitest-driver/WebDriverAgent/WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination id=27bef2dfc7a548065d848aba133087b07621aaa3 -configuration Debug -xcconfig /Users/praveen.kumar/Documents/appium-1.7.1/node_modules/appium-xcuitest-driver/WebDriverAgent/myconfig.xcconfig


ios_webkit_debug_proxy -c 27bef2dfc7a548065d848aba133087b07621aaa3:27753 -d


/Users/praveen.kumar/Documents/appium-1.7.1
Install command line Appium in above path - npm install

Check what all tools installed through npm:-  npm ls -g - -depth=0

After Installing Brew, run the below commands.
" brew install libimobiledevice -HEAD
" brew install ideviceinstaller
" brew install carthage
After that, run the below command.
" npm install -g ios-deploy
If you get any issues while installing the above command, run the below command.
" Sudo npm install -g ios-deploy -unsafe-perm=true -allow-root
After that run the below command:cd 
" Gem install xcPetty
If you get any issues while running the above command follow the below process.
" Brew install ruby
" Close the terminal and open again and run the xcPetty command again.
brew install ios-webkit-debug-proxy



DEVELPOMENT_TEAM = A2H7ES5F53
CODE_SIGN_IDENTITY = iPhone Developer

Scripts/bootstrap.sh -d

mkdir -p /Users/praveen.kumar/Documents/appium-1.7.2/node_modules/appium-xcuitest-driver/WebDriverAgent/Resources/WebDriverAgent.bundle



mkdir -p /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/Resources/WebDriverAgent.bundle



xcodebuild build-for-testing test-without-building -project /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination id=F1BAF035-B28F-4016-A7CF-AB5BCB0052AD -configuration Debug -xcconfig /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/myconfig.xcconfig


/usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent




node . -U 27bef2dfc7a548065d848aba133087b07621aaa3 --session-override --app /Users/praveen.kumar/Downloads/IPA/IPA-491/PayloadTest/Visible.app --full-reset —automation-name XCUITest

appium -U 27bef2dfc7a548065d848aba133087b07621aaa3 --session-override --app /Users/praveen.kumar/Downloads/IPA/IPA-491/PayloadProd/Visible.app --full-reset —automation-name XCUITest



Simulator Path

appium -U F1BAF035-B28F-4016-A7CF-AB5BCB0052AD --session-override --app /Users/praveen.kumar/Downloads/IPA/IPASimulator-461/Visible_461.app --full-reset —automation-name XCUITest

appium -U F9C4C1A8-186C-4D5A-AC32-775992F459A2 --session-override --app /Users/praveen.kumar/Downloads/IPA/IPA-626/PayloadSimulator/Visible.app --full-reset --automation-name XCUITest

appium -U F1BAF035-B28F-4016-A7CF-AB5BCB0052AD --session-override --app /Users/praveen.kumar/Downloads/IPA/IPASimulator-461/Visible_461.app --full-reset --automation-name XCUITest


User Name	Apple ID	Email ID	Dev / Tester
			


eb4e2da5e7d7c255e34c28df5b895b6bbd107442.   - Akash Phone UDID

{ platform:iOS Simulator, id:F1BAF035-B28F-4016-A7CF-AB5BCB0052AD, OS:11.3, name:iPhone 6s }
																
AppleID - thinairautomation@gmail.com  / Thinair123*



/Users/praveen.kumar/appium-1.7.1

/Users/praveen.kumar/node_modules/appium/node_modules/appium-xcuitest-driver

mkdir -p /Users/praveen.kumar/appium-1.7.1/node_modules/appium-xcuitest-driver/WebDriverAgent/Resources/WebDriverAgent.bundle

sudo rm -rf ~/Library/Developer/Xcode/DerivedData/WebDriverAgent-*

xcodebuild -project WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination 'id=eb4e2da5e7d7c255e34c28df5b895b6bbd107442' test


//*[@id="screenshotContainer"]/div/div/div/div/div/div[13]/div

eb4e2da5e7d7c255e34c28df5b895b6bbd107442. //Akash phone