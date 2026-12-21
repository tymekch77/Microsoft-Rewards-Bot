# - Microsoft Rewards Bot                                                 
Original source project: User0332/rewards-farmer     
                                                                           
I took the original project and reworked the automation to work with the Polish Microsoft Rewards interface. I also made a few changes to make the whole process easier to use.                             
The script starts automatically with Windows, so you don't have to launch it yourself.                                                              
Everything runs quietly in the background without opening browser tabs or command windows.                                     
The system keeps an activity and error log in MicroRewards.log, in case something goes wrong.                                     
To start it manually, simply double-click MicroRewards.vbs.                                     
- A few things worth mentioning                                                              
I decided to skip Visual Search because the Polish interface works differently from the US version. Adapting it would have required considerably more work than I wanted to put into this feature.                                     
For the question scripts, I used Bing Autosuggest instead of Ollama. This way, there's no need to download or run an additional AI model, which would take up quite a bit of disk space on my PC.                                     
- Requirements                                                              
To get everything working, you'll need:                                     
Python 3.12 or newer                                     
Microsoft Edge                                     
Microsoft Edge WebDriver                                     
That's pretty much it. Once everything is installed and configured, the bot can handle its daily tasks on its own.                                     
