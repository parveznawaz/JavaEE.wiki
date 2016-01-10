HTTP protocol is stateless. To make it state-full, server creates a HttpSessoin for each session. Container recogniges each client by sessionid. Session-ID can be found in jsessionid in HTTPResponse. Server replies with session-id, when the client sends the request first time. Sesson-id is put in the Cookie. For the sub sequent request/response, cookie is being exchanged. 

**Sending a session cookie in the RESPONSE**

    HttpSession session=request.getSession();

**Getting the session ID from the REQUEST**

    HttpSession session=request.getSession();

**Session also can be created, with HTTP session related listener's event.**
Interfaces are 
* HttpSessionListener           -- Lifecycle
* HttpSessionAttributeListener  -- Changes to attributes
* HttpSessionActivationListener -- Session migration
* HttpSessionBindingListener    -- Object binding
* HttpSessionIdListener         -- Changes to id


** Checking a session is created or already exists**

    session.isNew()

** How to get pre-existing session

    HttpSession session=request.getSession(false); //Passing false means it returns pre-existed session or null

    if (session == null)
    {
      session= request.getSession(); // create a new session
    }

getSession() and getSession(true) is same. It creates a new session if session does not exist.
    