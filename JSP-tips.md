### Comments

```jsp
<%-- … something here … --%>
```

### Includes

**See:** [What's the difference between including files with JSP include directive, JSP include action and using JSP Tag Files?](http://stackoverflow.com/a/14763794)

Static includes (compile time):

```jsp
<% @include file="path/to/file.jsp" %>
```

Dynamic includes (execution time):

```jsp
<jsp:include page="path/to/file.jsp" />
<c:import url="http://www.example.com/foo/bar.html" />
```