Для загрузки необходимых данных, используются следующие виды запросов:
* GET
* POST
* POST_MULTIPART
* PUT / POST_DATA

## GET
Пример использования GET-запросов:

        <request type="GET" url="http://e.mail.ru/cgi-bin/login?test=111" charset="UTF-8" required="true">	
        ...
        </request>

## POST
Пример использования POST-запросов с параметрами:

        <request type="POST" url="${provider.url}/login.asp?mode=1" required="true">
            <header name="Referer" value="${provider.url}/login.asp"/>
            <param name="S1" value="${var.bank}"/>
            <param name="T1" value="${account.login}"/>
            <param name="T2" value="${account.password}"/>

            <search regex="Несуществующий"><exception value="exception.login"/></search>
        </request>

Для любого запроса может быть добавлен заголовок <header>

## POST_MULTIPART
Multipart POST-запросы (http://ru.wikipedia.org/wiki/Multipart/form-data):

        <request type="POST_MULTIPART" url="${provider.url}/work.html" required="true" onError="exception.unavailable">
            <param name="sid3" value="${var.sid3}"/>
            <param name="user_input_timestamp" value="${function.time}"/>
            <param name="user_input_0" value="_root/INFO"/>
            <param name="user_input_1" value=""/>

        </request>

## PUT / POST_DATA
Используются для передачи произвольных данных через POST-запросы (без параметров).
Необходимы для SOAP (http+xml).
Обязательно использовать вместе с заголовком "Content-Type" и параметром "data":

        <request type="POST_DATA" url="${provider.url}/login/UniappService" required="true">
            <header name="Content-Type" value="text/x-gwt-rpc; charset=utf-8"/>
            <header name="x-gwt-module-base" value="${provider.url}/login"/>
            <header name="x-gwt-permutation" value="${var.Tb}"/>
            <param name="data" value="7|0|7|${provider.url}/login/|${var.gHb}|ru.stcompany.uniapp.client.action.rpc.UniappService|login|${var.lKb}|${var.login}|${account.password}|1|2|3|4|2|5|5|6|7|"/>

            <search regex="Успешная аутентификация" required="true" onError="exception.login"/>
        </request>