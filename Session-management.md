HTTP protocol is stateless. To make it state-full, server creates a HttpSessoin for each session. Container recognize each client by sessionid. Server replies with session-id, when the client sends the request first time. Sesson-id is put in the Cookie. For the sub sequent request/response, cookie is being exchanged. 

**Sending a session cookie in the RESPONSE**

    HttpSession session=request.getSession();

**Getting the session ID from the REQUEST**

    HttpSession session=request.getSession();

** Checking a session is created or already exists**

    session.isNew()