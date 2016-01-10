An attribute is an object set into one of three other servlet API objects  
1. ServletContext: All the servlet/JSP can set/get data. It is not thread safe.    
2. HttpServletRequest (or ServletRequest): For each session, servlets/JSP have access. For example: Shopping cart  
3. HttpSession: Servlet can set data and JSP view can get data.