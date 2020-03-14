# Login Activity Diagram
The following activity diagram explains the relationships between the system, the interface and
the database when a user of the system tries to login to the system.
The system and user are initially in an idle state. When the user wishes to log in, they are moved
to the log in page. The system’s command queue is then populated with the user’s login request.
The the request handler class then processes the student number entered by the user, and requests to
check the existence of that user in the database. 