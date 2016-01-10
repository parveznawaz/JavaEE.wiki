Request is forwarded from Servlet to JSP using RequestDispatcher. This interface has two method, forward and include.
Forward method is used to forward request to the resource (servlet and JSP).

Getting a RequestDispatcher from a ServletRequest

    RequestDispatcher view=request.getRequestDispatcher("result.jsp");

Getting a RequestDispatcher from a ServletContext

    RequestDispatcher view=getServletContext().getRequestDispatcher("/result.jsp");
    //You must use slash (/) when ServletContext is used.

 Calling forward() on a RequestDispatcher.

    view.forward(request,response);
