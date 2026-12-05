Multi-Agent AI Programming Tutor

Project overview

An AI-powered programming tutor that uses Google's Gemini API to provide beginner-friendly explanations for Python, Java and Generative AI topics. It routes questions to the appropriate specialist instructions and supports conversational follow-up questions through chat history.

1. Project objective

To develop an AI-based learning assistant that helps beginners understand programming and Generative AI concepts through interactive conversations and simple explanations.

2. Key features
  - Python Specialist: Explains Python concepts with simple examples.
  - Java Specialist: Provides beginner-friendly Java explanations.
  - GenAI Specialist: Explains Generative AI concepts.
  - Intelligent Question Routing: Selects specialist instructions based on keywords in the user's question.
  - Conversational Memory: Uses previous messages to understand follow-up questions.
  - Interactive Chat: Allows users to continue conversations until they type exit, bye or quit.
3. Technologies used
Technology	                   Purpose
Python                 	 Application development
Google Gemini API	       AI-generated responses
Google GenAI SDK      	 Gemini integration
Prompt Engineering	     Specialist instructions
Conditional Statements	 Question routing
Chat Sessions	           Conversation context

4. System workflow
        User enters a question
                  i
                  v
   Question keyword identification
                  i
                  v
    Select specialist instructions
                  i
                  v
              Python
                  i
                  v
                Java
                  i
                  v                
                GenAI
                  i
                  v
       Gemini generates the response

Display answer and continue conversation

5. How the project works
   1. The user enters a programming-related question.
   2. The application converts the question into lowercase.
   3. Keyword matching identifies the relevant specialist.
   4. The selected system instruction is passed to Gemini.
   5. Gemini generates a beginner-friendly response.
   6. The chat session maintains conversation context for follow-up questions.

6. Installation and setup

  Install the required library:
      pip install google-genai

  Configure your Gemini API key securely using an environment variable.
     Run the Python application:
          python app.py


7. Sample interaction

    User: What is Python?

   AI: Python is a high-level programming language.
   It is easy to learn and widely used in
   Data Science, AI and automation.

   User: Give me an example.

   AI: print("Hello, World!")


9. Future enhancements
  
  - Develop a Streamlit-based chatbot interface.
  - Add more programming language specialists.
  - Improve question classification.
  - Add code execution and debugging assistance.
  - Enhance conversation history management.

9. Conclusion

This project demonstrates how Generative AI, prompt engineering and conversational memory can be combined to create an interactive programming learning assistant. It provides a foundation for building intelligent, topic-specific AI tutoring applications.

Author: jeyaBlessy
