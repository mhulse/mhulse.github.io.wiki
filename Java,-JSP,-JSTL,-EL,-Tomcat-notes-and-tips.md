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

### Links

* [Stack Overflow: EL Wiki Page]

Dynamic includes (execution time):

```jsp
<jsp:include page="path/to/file.jsp" />
<c:import url="http://www.example.com/foo/bar.html" />
```

### To be sorted

```jsp
	<%--
		<c:set var="s" value="${request.getHeader('referer')}" />
		<%out.println(request.getHeader("referer"));%>
		(${s})
		${fn:contains(s, 'support-team.jsp')}
		if(request.getHeader("referer").indexOf("support-team.jsp") != -1)
	--%>
	${header.referer}, ${header['referer']}, ${param.from}, ${param['from']}
	<c:if test="${param.from == 'support-team'}">
		<a href="#" class="close-ish" onclick="history.go(-1);return false;">Close</a>
	</c:if>
```