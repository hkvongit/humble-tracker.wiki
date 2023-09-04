Normally for error logging and monitoring we use some built in solutions like Sentry or LogRocket. For simple application these may be overkill. For a small application, we need a small solution for error logging.

# Requirements
1. We need to send the logs via an API.
2. Currently we need only support for a single project. Will see in future if anyone request for the project based segregation.
3. Authentication by secret key is enough for now.
4. A minimal UI is required to see and filter the logs.
