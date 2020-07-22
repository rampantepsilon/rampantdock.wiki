## TweetDeck Standalone Client - Installation Instructions
To install from the Source, you will need the following:
* Any Windows or Linux distribution (Windows 10 and Ubuntu 18.04 are the only tested operating systems. However, the app should work on WinXP+ and any other Linux distro)
* npm
* git
* Command Prompt/Terminal

### Windows
In Command Prompt, navigate the folder you want the project to be in. Then, type 'git clone https://github.com/rampantepsilon/tweetdeck.git'. This will copy the source files to a folder called tweetdeck.

Once complete, navigate into tweetdeck's folder and type 'npm i'. This will install all of the needed node_modules to run the program.

After that's complete, type 'npm start' to run the application. To create a build from this version, type 'npm run package-win32' (32-bit systems) or 'npm run package-win64' (64-bit systems) this will build .exe files to run the application.

### Linux
Follow the instructions above for Linux builds. However, when creating a build use 'npm run package-linux' instead. This will provide a file that will need to be executed like in the Releases

### MacOSx
Instructions for MacOSx will not be displayed unless there's a demand for support.