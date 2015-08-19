Translation is done utilising key value pairs under the i18n package in the Security Shepherd Project. When a user selects a language or the value from the browser header "Accept-Language" is received by the server the translation kicks in and translates the application on the session level. Translation is done using the Java JSTL library under lib/jstl-1.2.jar.

### Property Files
The key value pairs are stored in .properties files in i18n package which is structured to match that of the JSP files so that managing translation does not get out of control.

English Strings are stored in files that contain no underscore;


`zf8ed52591579339e590e0726c7b24009f3ac54cdff1b81a65db1688d86efb3a.properties`


which contains the key = value


`title.question.xss = What is Cross Site Scripting (XSS)?`

`example.xss.1 = &lt;SCRIPT&gt;<a>alert(&#39;XSS&#39;)</a>&lt;/SCRIPT&gt;`


As you can see you displaying and rendering HTML is not an issue here

I've tried to make keys as descriptive as possible with formats like;
* title.question
* paragraph.text
* sentence.info

This helps in the long run when looking at JSPs that no longer contain English Strings

If you are translating for a particular language you need to copy the English file and append and underscore plus the country code you are translating for. An example of which can be seen in the XSS level;
* English = zf8ed52591579339e590e0726c7b24009f3ac54cdff1b81a65db1688d86efb3a.properties
* Spanish = zf8ed52591579339e590e0726c7b24009f3ac54cdff1b81a65db1688d86efb3a_es.properties
* Irish = zf8ed52591579339e590e0726c7b24009f3ac54cdff1b81a65db1688d86efb3a_ga.properties
* Chinese = zf8ed52591579339e590e0726c7b24009f3ac54cdff1b81a65db1688d86efb3a_zh.properties

Once you've copied the English file and appended the underscore plus country code then you can start adding the translation by changing the value. Do not edit the key!

### JSP
On a JSP page you need to change the encoding from iso-8859-1 to UTF-8 (at the minute this is needed to support Chinese but in the future this will support other languages too)

At the top of each JSP page remove;


`<%@ page contentType="text/html; charset=iso-8859-1" `


And replace with


`<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"` 


Then add the following references;


`<%@page import="java.util.Locale"%>`

`<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>`

`<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>`



Add the following "fmt" tags so that the language is set for the page from the session


`<fmt:requestEncoding value="UTF-8" />`

`<fmt:setLocale value="${lang}" />`


You then need to reference the property file containing the key values pairs. The example below pulls in the key values from the XSS level property file.


`<fmt:setBundle basename="i18n.lessons.xss.zf8ed52591579339e590e0726c7b24009f3ac54cdff1b81a65db1688d86efb3a" />`

On each page you need to replace the English string with an FMT markup


`<fmt:message key="title.question.xss" />`


What's happening here is you're referencing the key `title.question.xss` which the value in English is What is Cross Site Scripting (XSS)?

Thats' it just replace all the English strings with the FMT markup and you're done.

### Servlets
In Shepherd not all Strings come from JSP. Some are returned by Servlets making the process for translating different. You still use the .properties files but in the Servlet code you firstly need to import some libraries;


`import java.util.Locale;`

`import java.util.ResourceBundle;`



I set the default locale to English if it's not set the locale will be picked up on the local machine and set for the application on initial launch.


`Locale.setDefault(new Locale("en"));`


The resource bundle will need the session variable "lang" passed into it to pick up on the change of language from the session. Firstly take in the string lang and create a locale with it. 

`Locale locale = new Locale(lang);`

You need to then point the bundle to the location of the .properties files you wish to use and pass in the locale variable.

`ResourceBundle bundle = ResourceBundle.getBundle("i18n.text", locale);`



Finally when outputting reference the key within those .properties files;


`+ "<div class='menuButton'>" + bundle.getString("getter.button.nextChallenge")+ "</div>" `