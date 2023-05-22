[To table of content](table-of-content)

The result of evaluating of API is a session.

In the list of sessions there are following fields:
  - SessionId - id of session
  - Started on - timestamp when session was started
  - Finished on - timestamp when session was finished. Can be empty if session in progress or there was an error while evaluating API
  - Provider code - API id, Provider code, value of field /code from API definition
  - API info - Provider code, value of field /code from API definition 
  - KB codes - KB code, value of field /kb/code from KB definition
  - No error - percent of prompts answer of which is the same as expected
  - Fail - percent of prompts answer of which is different from expected
  - System Error - percent of quests of API ended with system error, i.e. timeout, 50x or 4xx HTTP error codes
  - Errors - navigate to the list of errors for specific sessions. All types of errors (evaluating and system) will be shown
  - Delete - delete this session



