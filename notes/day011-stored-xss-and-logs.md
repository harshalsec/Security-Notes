# Day 11 -- Stored XSS and SOC Logs

## Mastery Questions: Corrected Answers and Explanations

> These notes contain corrected answers based on the Day 11 lesson. The
> explanations focus on understanding the behaviour of the application,
> the browser and the SOC investigation process.

------------------------------------------------------------------------

# 1. WAPT -- Stored XSS

## Q1. Explain Stored XSS using the college noticeboard analogy.

Imagine that someone pins a malicious comment on a college noticeboard.
The comment remains there, and every student who reads it may be exposed
to the same malicious content.

Stored Cross-Site Scripting (Stored XSS) works in a similar way. An
attacker submits input containing JavaScript to an application. The
application stores that input, for example, in a database or another
persistent storage system. If the application later displays that input
without suitable context-aware output encoding or sanitisation, a
visitor's browser may interpret it as executable content.

A tester should first use a harmless marker, such as `XSS_TEST_123`, to
understand where the input appears in the response. The tester then
inspects the output context, such as an HTML text node, an HTML
attribute, a JavaScript context or a URL context. In an authorised lab,
a harmless proof-of-execution test can then be selected for that
context.

When another user visits the affected page, the application retrieves
and displays the stored content. If it is interpreted as executable
JavaScript, the browser executes it in the context of that website.

**Important:** Stored XSS is defined by the persistence of the input,
not by the use of a database specifically. The data could be stored in a
database, file or another persistent system.

## Q2. Why does Stored XSS not normally require a victim to click a specially crafted link?

Stored XSS usually does not require a victim to open a specially crafted
link because the malicious input has already been saved by the
application.

The victim only needs to visit the affected page where the stored
content is displayed. The server retrieves the saved content and
includes it in the response. If the application handles that content
unsafely, the victim's browser may execute the injected JavaScript while
rendering the page.

This differs from many Reflected XSS cases, where the victim must make a
request containing the malicious input, often by opening a crafted URL.

## Q3. What is the difference between Reflected XSS and Stored XSS?

**Reflected XSS:** The malicious input is included in a request and
reflected in the server's response, usually without being persistently
stored. If the response handles the input unsafely, the browser may
execute it. A victim commonly needs to open a crafted link or otherwise
submit a crafted request.

**Stored XSS:** The malicious input is saved by the application and
displayed later. If the application handles it unsafely, another user
who visits the affected page may trigger the issue without opening a
specially crafted link.

The main difference is persistence:

-   Reflected XSS: input is reflected in the immediate response.
-   Stored XSS: input is saved and displayed in a later response.

The severity of either vulnerability depends on the affected
functionality, who can view the content and what the script can do.

## Q4. Why is a comment box a common place to test for Stored XSS?

A comment box is a common testing location because applications often
save submitted comments and display them to other users later.

For example, a forum may store a comment and show it whenever someone
opens the discussion page. If the application does not safely handle
user-supplied content when displaying it, the comment may create a
Stored XSS vulnerability.

Other common places to investigate include profile names, reviews,
support tickets, chat messages and forum posts.

A comment box is only a possible testing location; its presence does not
automatically mean that it is vulnerable.

## Q5. Why should a tester check the page using a second account?

A tester should use a second authorised account to verify whether the
stored content is visible to another user.

This helps establish whether:

1.  The input was actually saved.
2.  The application displays it after the original submission.
3.  Another user can access the affected page.
4.  The behaviour is different for users with different roles or
    permissions.

Testing with a second account is important because Stored XSS can affect
users other than the person who submitted the input. It also helps
identify role-specific behaviour, such as a moderator viewing content in
an administrative interface.

## Q6. What is context-aware output encoding?

Context-aware output encoding means converting untrusted data into a
safe representation according to the exact location where the
application places that data in its output.

Different contexts require different protections. For example:

-   **HTML text context:** HTML entity encoding helps ensure that input
    is treated as text rather than HTML markup.
-   **HTML attribute context:** Use properly quoted attributes and
    attribute-safe encoding.
-   **JavaScript context:** Avoid inserting untrusted data into
    executable JavaScript. Where unavoidable, use context-appropriate
    encoding and safe design.
-   **URL context:** Validate allowed URL schemes and destinations, and
    apply appropriate URL handling.

The purpose is to make sure that user input is treated as data rather
than being interpreted as executable code.

Input validation is useful, but it is not a replacement for safe output
handling. For rich HTML content, use a trusted HTML sanitiser with a
restrictive allowlist.

## Q7. Why does Burp Repeater alone not prove that JavaScript executed?

Burp Repeater is useful for sending and modifying HTTP requests and
inspecting server responses. It helps a tester understand how the
application processes input and where that input appears in the
response.

However, Repeater does not behave like a normal browser rendering the
page. Seeing a payload in an HTTP response does not prove that the
browser executed it.

To verify execution in an authorised lab, the tester should:

1.  Submit the test input.
2.  Inspect the resulting HTTP response in Burp.
3.  Open the affected page in the browser.
4.  Observe whether the harmless proof-of-execution test actually runs.

A vulnerability report should distinguish between input being reflected
or stored and JavaScript execution being demonstrated.

## Q8. How can HttpOnly cookies reduce the impact of XSS without fixing the vulnerability?

The `HttpOnly` cookie attribute prevents client-side JavaScript from
directly reading that cookie through browser APIs such as
`document.cookie`.

This can reduce the risk of an attacker stealing that particular cookie
through JavaScript.

However, HttpOnly does not remove the XSS vulnerability. JavaScript
running in the victim's browser may still be able to interact with the
page and perform actions available to the victim's authenticated
session.

For example, depending on the application's protections, the script may
interact with forms, read information displayed on the page or trigger
actions through the victim's browser.

Therefore, HttpOnly is a defence-in-depth measure. Developers must still
fix the underlying XSS flaw using safe output handling, secure coding
practices and appropriate testing.

------------------------------------------------------------------------

# 2. SOC -- XSS and Log Analysis

## Q9. Why might a normal access log show a POST request without showing the submitted XSS payload?

A normal web server access log commonly records metadata about an HTTP
request, such as:

-   Client IP address.
-   Date and time.
-   HTTP method, such as GET or POST.
-   Requested path.
-   HTTP status code.
-   Response size.
-   Sometimes the user agent and referrer.

The exact fields depend on the server and its logging configuration.

A standard access log often does not record the complete body of a POST
request. Therefore, it may show that a user submitted a comment through
`POST /comments` without showing the actual comment or payload.

To investigate further, a SOC analyst may need to correlate access logs
with application logs, WAF logs, request-body logging where
appropriately configured, database audit records and other relevant
security telemetry.

Burp history can help a tester inspect requests during an authorised
test, but it is not a replacement for production server logs.

## Q10. Why might Reflected XSS be easier to spot in an access log?

Reflected XSS may be easier to spot in an access log when the suspicious
input is included in the URL query string or requested path.

For example, a suspicious request may contain URL-encoded characters
such as `%3Cscript`. If the web server logs the requested URL, an
analyst may find those indicators using tools such as `grep`.

However, not every Reflected XSS attempt will be visible in an access
log. The input could be submitted in a POST request body, which a normal
access log may not record.

A suspicious string in a log is an investigation lead, not proof that
XSS executed.

## Q11. What does `%3Cscript` represent?

`%3Cscript` is a URL-encoded representation of `<script`.

The breakdown is:

-   `%3C` represents `<`.
-   `%3E` represents `>`.
-   Therefore, `%3Cscript` represents `<script`.

Percent encoding represents certain characters using a percent sign
followed by two hexadecimal digits.

## Q12. What is the difference between a suspicious log match and a confirmed XSS incident?

A suspicious log match occurs when a search tool finds a pattern that
may be associated with XSS, such as `<script`, `%3Cscript`, `onerror=`
or `javascript:`.

However, these strings can sometimes appear in harmless situations, such
as security testing, documentation, discussions or legitimate
application data. Attackers may also use different encodings or
techniques that a simple keyword search will not detect.

A confirmed XSS incident requires further investigation. An analyst
should examine the request, application behaviour, response context and
relevant telemetry to determine whether untrusted input was handled
unsafely and whether browser-side execution occurred.

The analyst should also assess the affected users, application
functionality and potential impact.

**Remember:** A grep match is an indicator, not confirmation of
successful exploitation.

## Q13. Why should a SOC analyst correlate application logs, WAF logs and access logs?

A SOC analyst should correlate different log sources because each source
provides a different part of the investigation.

-   **Access logs:** Show request metadata, such as IP address,
    timestamp, method, path and status code.
-   **Application logs:** May show application events, validation
    failures, user actions and errors.
-   **WAF logs:** May record suspicious requests, matched rules and
    blocked or allowed traffic.

By comparing timestamps, endpoints, request identifiers and available
user or session information, an analyst can build a more complete
timeline.

For example, the analyst may identify a suspicious comment submission in
application or WAF logs and then investigate whether other users later
accessed the affected page.

Correlation helps distinguish false positives from genuine security
incidents. However, a matching IP address alone does not prove that the
same person performed every action; proxies, shared networks and other
factors can affect attribution.

## Q14. What does the following command do?

``` bash
grep -iE "%3Cscript|<script|onerror=" access.log
```

This command searches the `access.log` file for lines containing any of
the specified patterns.

Explanation:

-   `grep`: Searches text for matching patterns.
-   `-i`: Makes the search case-insensitive, so uppercase and lowercase
    variations can match.
-   `-E`: Enables Extended Regular Expressions.
-   `"%3Cscript|<script|onerror="`: Searches for `%3Cscript`, `<script`
    or `onerror=`.
-   `access.log`: The file being searched.
-   `|`: In this regular expression, it means OR.

The command prints matching lines to the terminal.

**Important:** The command only finds matching text. It does not prove
that an XSS vulnerability was exploited or that JavaScript executed. It
may also miss payloads that use different encodings or patterns.

------------------------------------------------------------------------

# 3. Practical Scenario -- Mastery Test

## Scenario

A forum allows users to set their display names.

You set your display name to a test string containing JavaScript.
Nothing happens when you open your own profile.

Later, a moderator visits your profile, and an XSS-related security
alert appears.

## Q1. What might be different about where your display name was rendered and which user viewed it?

The display name may be rendered differently in the normal user's
profile page and the moderator's interface.

For example, the normal profile page may display the name as ordinary
HTML text, while the moderator's dashboard may place the same value
inside a different HTML context, such as an HTML attribute or another
component.

Because the output context is different, the same input may be handled
safely in one location but unsafely in another.

The moderator may also have access to a page or administrative component
that is not available to an ordinary user.

This demonstrates why a tester should examine every relevant place where
user-controlled data is displayed, including pages viewed by users with
different roles.

An XSS-related alert does not, by itself, prove that JavaScript executed
in the moderator's browser. The analyst must examine the alert's source
and supporting evidence to determine whether it represents a detected
suspicious input or confirmed browser-side execution.

## Q2. Why might the normal access log fail to show the actual payload that caused the issue?

A normal access log may record the request method, URL path, timestamp,
client IP address and response status without recording the full POST
request body.

If the display name was submitted through a POST request or JSON body,
the access log may show the submission endpoint but not the actual
display-name value.

The analyst may therefore need to investigate application logs, WAF
logs, request-body telemetry where available and other relevant records.

The analyst should also correlate the original submission with later
requests to the profile or moderator page. This can help establish how
the stored value was submitted and where it was later displayed.

------------------------------------------------------------------------

# 4. Important Revision Points

1.  **Stored XSS:** User input is persisted and later displayed
    unsafely.
2.  **Reflected XSS:** Request input is reflected in the immediate
    response.
3.  **Root cause:** Unsafe handling of untrusted data in an output
    context.
4.  **Main prevention:** Context-aware output encoding, safe APIs and
    sanitisation where rich HTML is required.
5.  **Second account:** Helps verify whether another authorised user can
    access the stored content.
6.  **Burp Repeater:** Inspects HTTP traffic; a browser is needed to
    verify browser-side execution.
7.  **HttpOnly:** Prevents JavaScript from directly reading the
    protected cookie, but does not fix XSS.
8.  **Access logs:** Often contain request metadata, not the full POST
    body.
9.  **`%3C`:** URL encoding for `<`.
10. **`grep -iE`:** Case-insensitive search using Extended Regular
    Expressions.
11. **Suspicious match:** An investigation lead, not proof of
    exploitation.
12. **Log correlation:** Combines evidence from multiple sources to
    build an investigation timeline.

## Memory Trick -- SOC Investigation

**Detect → Identify → Correlate → Verify → Assess → Report**

-   Detect suspicious indicators.
-   Identify the source, account, endpoint and timestamp.
-   Correlate access, application and WAF logs.
-   Verify whether the application handled the input unsafely and
    whether execution occurred.
-   Assess affected users and potential impact.
-   Report the findings with supporting evidence.

------------------------------------------------------------------------

# 5. Personal Revision Checklist

Use this checklist after completing the authorised lab exercises:

-   [ ] I can explain Stored XSS using the noticeboard analogy.
-   [ ] I can distinguish Stored XSS from Reflected XSS.
-   [ ] I can identify the output context of user-controlled input.
-   [ ] I understand why a second account is useful during testing.
-   [ ] I can explain why Burp Repeater alone does not prove JavaScript
    execution.
-   [ ] I can explain the purpose and limitation of HttpOnly cookies.
-   [ ] I understand why access logs may not contain POST request
    bodies.
-   [ ] I can explain URL encoding such as `%3C` and `%3E`.
-   [ ] I can use the `grep -iE` command and explain each option.
-   [ ] I can distinguish a suspicious log match from a confirmed
    incident.
-   [ ] I can explain how a SOC analyst correlates different log
    sources.

## Lab Results -- Fill In After Completion

Do not claim a lab is completed until you have actually solved it.

  -----------------------------------------------------------------------
  Lab / Practice          Status                  Key observation
  ----------------------- ----------------------- -----------------------
  PortSwigger Stored XSS  Not recorded            Add your observation
  -- HTML context                                 

  PortSwigger Stored XSS  Not recorded            Add your observation
  -- anchor `href`                                
  context                                         

  Local Juice Shop        Not recorded            Add your observation
  practice                                        

  SOC log analysis        Not recorded            Add your observation
  practice                                        
  -----------------------------------------------------------------------
