1. Last Meeting (Nov 5, 2019)
* Add qualitative questions to assess the software at the end of the questionnaire
* Look into NLP Named-Entity recognition (Wit.ai, PyTorch)
* Word vectors
     * not looking at ASCII text and compare
     * Take words and change to a vector of numbers
     * Two words with similar meanings have similar numbers (close vectors)
* Industrial engineering prof (possible resource for improving questions) -> Don't worry about improving q's as much -> just base it on MI textbook
* **TODO** get a working MVP

2. Progress report
   * Tim - merged backend functions done by Rupan and myself into one git branch (the master branch).
      * Storing the user's values into a dictionary data structure.
      * Meat of the conversation (asking for behaviours and goals/plans) and storing the input.
   * Matthew - set up the front end rest API using Django. Implemented basic front end users can use to send messages. 
   * Rupan - Worked on the Ethics form. [link to ethics form](https://github.com/DragonMural/Reflection-Chat-Bot/blob/master/.documents/ethicsForm.doc.pdf)
   * Shihan - updated questionnaires, add value specific questions & questions help identify important values. 
     Start looking at Django.
   
3. MVP 
   * UI (text box, display of convo, chat room) 	
   * rasa backend - decent convo tree implemented 	
   * one-time conversation	
   * integration of UI and rasa backend

4. next steps
   * Matthew - Integrate back end chatbot (rasa) with front end ui. Enhance UI with selection tool for choosing values (click on cards instead of typing value)
        * https://rasa.com/docs/rasa/api/http-api/#tag/Server-Information
   * Tim - clean up config files (stories.md), add validate features. Update backend to include quantitative/qualitative questions at the end. 
   * Shihan - integration of frontend and backend. `Nov 19` 
   * Rupan - Looking into word vectors 
   * All - Divide up work for final proposal.

