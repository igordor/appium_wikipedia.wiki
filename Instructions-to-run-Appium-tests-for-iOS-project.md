### Run Cucumber Tests

1. Open you terminal. 
2. cd to /home_directory
3. Clone appium_wikipedia repository `git clone https://github.com/igordor/appium_wikipedia.git`
4. cd to appium_wikipedia directory
5. run `bundle install `
6. Launch Appium.app and start Appium server ( see instructions to configure appium server)
7. type `cucumber` and hit return key

### Configure Appium App to work with Xcode 7
**Precondition:**
* download Xcode 7
* Download and install Xcode 7 ( if you have older version, upgrade please)
https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12
*  Install Xcode Command Line Tools ( run this command regardless)
`xcode-select --install`
*  Install/udpate Homebrew 
How to check if you have Homebrew installed?  Open terminal and type:
`brew` 
If you see help menu printed out, then you have it. Next step is to update it. 
`brew update`
* If do not see brew installed, use following command to install it:

`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* Install NodeJS (which includes node package manager as well (NPM)) using brew command 
`brew install node`
* run to check if everything is OK `brew doctor`

1. Clone this Appium git to your local `git clone https://github.com/appium/appium.git`
2. Once the download is complete, cd to `/appium` and run `reset.sh`
3. Open Appium Client
4. Select "Developer settings" and enable it.
5. Select Use External NodeJS Binary to "Your local node bin folder path"
6. Select Use External Appium Package to "Your Appium Local clone folder path"
7. Start the Appium Server.
