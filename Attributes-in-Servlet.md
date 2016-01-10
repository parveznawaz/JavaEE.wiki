An attribute is an object set into one of three other servlet API objects  
1. ServletContext: All the servlet/JSP can set/get data. It is not thread safe.    
2. HttpServletRequest (or ServletRequest): For each session, servlets/JSP have access. For example: Shopping cart  
3. HttpSession: Servlet can set data and JSP view can get data.  


As ServletContext is not thread safe, it is recommended to make call to get/set method under synchronized block.  
To be noted that, all other servlet should synchronizes on the ServletContext.


    synchronized(getServletContext())  
    {  
      getServletContext().setAttribute("adminEmail","admin@email.com");  
      out.println(getServletContext().getAttribute("adminEmail"));  
    } 