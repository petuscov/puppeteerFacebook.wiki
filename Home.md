Welcome to the puppeteerFacebook wiki!


This is a project whose intention is help developers to have a quick analysis of their chatbots developed for Messenger. 

To get started, clone this project, run `npm install` in order to install dependencies like chromium, required packages, etc. (chromium may require further steps)

Once this has been done, you have to modify the file _.env_, and insert the credentials of a registered and functional Messenger account, and the credentials of your MySQL connection (if you want to store results in a db). All without quotation marks "".
> (DISCLAIMER: Neither this repository and his owner take responsibility of accounts banned for spam detection, this shouldn't happen and has not been registered by making a normal use of this tool, but it is a possibility that is real).

Then, you can either run `npm run analysis [botName]` if you want a simple analysis, or `npm run visual_analysis [botName]` if you want to have the information that is being collected about the chatbot in real time.
