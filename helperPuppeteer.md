This is the information about the module developed to interact with puppeteer. 

Here, the most important function and hence the most attractive to developers to improve it and make use of it in future works, is the listenBotResponse function, which goal is to wait for bot responses in Messenger for 7 seconds (and 3 extra seconds after last message has been received), and process those received messages to get if them contains images, emojis, buttons and path to them, etc.

* loginWithUser(userName,userPassword,page): Performs login in messenger with specified user/password.

>    @param  {String} - userName - user to perform login.
>    @param  {String} - userPassword - password to perform login.
>    @param  {Page} - Puppeteer API Page instance.

* getBasicInfo: Gets id, name and likes of the bot being analyzed. (NOTE: User being use must have english language configured in Messenger).

>    @param  {Page} - Puppeteer API Page instance.

* startBotConversation: Tries to identify the initial button 'Get started' of a chatbot. If that initial button is not present, the promise that is returned will be rejected. The start of the interaction with the bot (if we are in front of a real bot), must be performed 'manually' sending a initial message with 'writeMessage' function. 

>    @param  {Page} - Puppeteer API Page instance.

* closeCurrentBotConversation: Closes current bot conversation.

>    @param  {Page} - Puppeteer API Page instance.

* closeAllBotConversations: Closes all existent bot conversations in messenger.

>    @param  {Page} - Puppeteer API Page instance.

* writeMessage: function that sends a message to a specified bot.

>    @param  {Page} - Puppeteer API Page instance.
>    @param  {String} - Message to send to bot. 
> 
>    @return Promise - resolved on sucessful message send, rejected on bad botname/botid provided.

* listenBotResponse: The most important function, it executes a function in headless browser with puppeteer's function 'evaluate', and in that callback function, API MutationObserver is used in order to detect added nodes in DOM, (the new messages). With that callback function, helper functions are also passed to process those messages and convert them into structured objects. 

>    @param  {Page} - Puppeteer API Page instance.
>
>    @return {Array}
>
>       [0] {Object} 
>
>                   {number} - time: time it took the bot to respond with message.
>
>                   {Array[Object]} - nodes: Array of Object, each one correspondant with each received message/element, processed.
>
>       
>       [1] {Object} 
>
>                   {number} - time: time it took the bot to show bottom buttons.
>
>                   {Array[ElementHandle]} - Array of elements, each one correspondant with each button added to the DOM. 