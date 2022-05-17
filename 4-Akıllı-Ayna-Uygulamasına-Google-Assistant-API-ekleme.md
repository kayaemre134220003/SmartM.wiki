https://wiki.bugsounet.fr/en/MMM-GoogleAssistant

4.1	Yükleme
4.1.1	Ön gereksinimler
MagicMirror v2.18.0 and more
MagicMirror must NOT be installed with sudo command
MagicMirror must be installed according to the magicmirror website (and NOT with any other internet tutorial!)

4.1.2	Gereksinimler

OS: Raspbian 11 // (Bullseye -- 32-bit Version) is needed or debian 11
RPI 3b+ or more
Node: v14.x.x
npm: = v6.14.15 (some trouble with v7.x and more)
Linux: tested and developed on Linux Debian 11
720p // HD screen or more

GoogleAsistant indirme kodları:
cd ~/MagicMirror/modules
git clone https://github.com/bugsounet/MMM-GoogleAssistant

cd MMM-GoogleAssistant
npm install
4.2	Proje Oluşturma
4.2.1	Cloud.google sistemine kayıt olma
Use your current gmail mail address (same like your phone)
Connect to Cloud Platform Console: https://console.cloud.google.com/welcome?project=smartm-v3

Agree and Continue

 
Create new project
Open project manager

 
Create new project

 
Enter your project name and Create

 
Your new project is now created !

 
4.2.2	Prepare Project with API
Enable Google Assistant API for your project in the Cloud Platform Console
Follow this step
In the left menu select APIs & Services and Library

 
API Library search

 
Google Asssitant API search

 
Enable Google Assistant API

 
Wait for activation

 
Make the same process with this APIs:
Photos Library API (needed if you use EXT-GooglePhotos)
YouTube Data API v3 (needed if you use EXT-YouTube or EXT-YouTubeVLC)
4.2.3	Prepare OAuth Consent Screen setup
Navigate to APIs & Services > OAuth Consent Screen. At first, you'll be asked which user type would use your project. Just select External.

 
Enter the app name (MMM-GoogleAssistant) and select your email adress in user support email field

 
Enter again your email adress for developer contact information

 
and save and continue
Next part (scope) nothing to do ... just save and continue
Test users add again your own email address

 
and save and continue
Verify your OAuth consent screen and if all is ok Back to Dashboard
4.2.4	Create Credentials
In the left menu select credentials and Create Credentials
 
Select OAuth client ID from the menu

 
Select Web application from the application type menu

 
Enter the Name of the OAuth client (MMM-GoogleAssistant) and Authorized redirect URIs as https://googleassistant.bugsounet.fr

 
and create  
Download the JSON file
save it (for backup), rename it to credentials.json and past it into MMM-GoogleAssistant directory
4.2.5	publish your application
You need to publish your app, just click on PUBLISH APP

 
Accept any conditions and the result will be in production

 

