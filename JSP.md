 - taglibs:

`<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>`

`<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>`

`<%@ taglib uri="http://www.springframework.org/tags/form" prefix="sf"%>`

`<%@ taglib uri="http://java.sun.com/jsp/jstl/functions" prefix="fn" %> `

`<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>``


 - przegladanie list:

    `<c:forEach items="${competenceEntry.value}" var="behaviorEntry" varStatus="status">`

	`<tr>`
		`<c:set var="consistent" value="false" />`

		`<c:set var="grade" value="0" />`

		`<c:if test="${taskgrades[behaviorEntry.key]!=null}">`

		   `<c:set var="grade" value="${taskgrades[behaviorEntry.key]}" />`

		    `<c:set var="consistent" value="true" />`

		`</c:if>`

        `...`

  - dodawanie klasy CSS

   `<c:set var="btnClass">`

	`<c:choose>`

		`<c:when test="${readonly}">disabled</c:when>`

		`<c:when test="${finalGrades[b.key]!=null}">success</c:when>`

		`<c:when test="${!readonly && !consistent}">danger</c:when>`

		`<c:when test="${!readonly && consistent}">info</c:when>`

		`<c:otherwise>danger</c:otherwise>`

	`</c:choose>`

    `</c:set>`

    `<td>`

	`<a ${(readonly) ? 'disabled="disabled"' : ''} class="btn btn-block btn-lg btn-${btnClass} "></a>	`

    `</td>`



- choose

        <c:choose>
        <c:when test="${!consistent}">
        ...
        </c:when>
        <c:when test="${readonly}">
        ...
        </c:when>
        <c:otherwise>
        ...
        </c:otherwise>
        </c:choose>

- set/choose

        <c:set var="btnClass">
        <c:choose>
        <c:when test="${readonly}">disabled</c:when>
        <c:when test="${finalGrades[behaviorEntry.key]!=null}">success</c:when>
        <c:otherwise>danger</c:otherwise>
        </c:choose>
        </c:set>

-if

        <c:if test="${!readonly}">
        ...
        </c:if>

        <c:if test="${notes[behaviorEntry.key] != null}">
        ...
        </c:if>

- foreach:

        <c:forEach items="${b.value}" var="br" varStatus="status">
        <tr>
        <td>${status.count}. ${br.name}</td>
        ...


        <c:forEach items="${cands}" var="cand">
        ...
        </c:forEach>
        <c:if test="${fn:length(cand)==0}">
        <tr>
        <td align="center" colspan="3">- nie zdefiniowano żadnego  -</td>
        </tr>
        </c:if>


- security

        <sec:authorize access="hasRole('assessor')">
        ...						
        </sec:authorize>
        <sec:authorize access="!hasRole('assessor')">
        ...
        </sec:authorize>

- link/url
        <a href="<c:url value="/rest1/rest2/rest3/${cand.id}" />" onclick="return confirm('Czy na pewno chcesz usunąć ?')">Usuń</a>

        <a href="<c:url value="/rest1/rest2/rest3/${position.id}/cands/${cand.id}" />">Podsumowanie</a>


        <form method="post" action="<c:url value="/rest1/rest2/rest3/cand/${cand.id}" />">
