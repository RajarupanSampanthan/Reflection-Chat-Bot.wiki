1. From the last meeting: 
   - A demo of what was currently working
   - Submitted the project proposal for review - any suggestions regarding this? Specifically around the use of ML in the project (do you feel these additions are realistic and valuable to the final goal?) (We proposed implementing sentiment analysis to interpret positive/negative emotions in the responses and using ML to identify the key points of the users response to construct unique responses to the users input)


2. Progress Report:
   - Tim: Worked on handlers for the "unhappy path", which is when the users enter something the bot is not expected (for example, "what do you spend your time doing?" and the user answers "hello".) The bot used to crash in this scenario, now it asks the user to rephrase. 
   - Matt: Updated UI, fixed bugs and made sending to and fetching from the chatbot backend more reliable, added consent form on page load (is there a template for what to put in the consent form?), designed a final UI (yet to implement), hosting the bot on firebase. 
   - Rupan: Fixed local environment, looking at pipelines.
   - Shihan: Looking at how to host rasa x for training. 

3. Next steps:
   - Refine questionnaire - some questions are repetitive. After this is done fully implement the questionnaire. (Add questions for measuring success of chatbot, and allow user to enter multiple values and go through the questions for each)
   - Testing the bot ourselves and working out any bugs
   - Implementing the final UI
   - Begin implementing sentiment analysis 

 