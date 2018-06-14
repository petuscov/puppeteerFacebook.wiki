  Module with functions that simplify the work with the analyzed response (processed) as it is returned by function 'listenBot' of module helperPuppeteer.  

 * getText(botResponse): Obtains text of a botResponse object. Returns a string.

 * containsEmojis(botResponse): returns a boolean that indicates if a botResponse object contains emojis.

 * containsMultimedia(botResponse): returns a boolean that indicates if a botResponse object contains multimedia items (image, video, audio).

 * getButtons(botResponse): returns an array with the buttons of a botResponse object.

 * checkInitialMsgUseful(text, buttons): returns a boolean that represents if the initial message is useful. Heuristics are used here, and user may need to adapt them to his needs or requierments.
 
 * checkHelpCommandUseful(text, buttons): returns a boolean that represents if the bot provides a help message and it is useful. Heuristics are used here, and user may need to adapt them to his needs or requierments.

 * checkVariations(arrayMessages): returns a boolean that indicates if the messages of the array received are different or not.

 * checkAdmitsTypos(text, arrayRandoms): returns a boolean that indicates if the received responses are consequence of the correct interpretation of messages with typos sent to the bot.