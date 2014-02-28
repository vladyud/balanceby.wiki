<?xml version="1.0" encoding="utf-8"?>
<provider url="http://erahost.org/">
    <search value="${property.domain}" regex="\$">
        <!-- Если значение property.domain не задано, значит диалог ещё не вызывался. -->
        <!-- В случае отмены - ошибка авторизации (exception.login). -->
        <!-- Результат выбора сохраняется в переменной var.domain -->
        <dialog type="LIST" var="domain" required="true" onError="exception.login">
            <!-- Заголовок диалога -->
            <param name="dialog.title" value="Balance BY > Erahost > услуги"/>
            <!-- Элементы списка значений -->
            <param name="Лицензии ISPsystem" value="https://my.erahost.org/manager/billmgr?startpage=software"/>
            <param name="Доменные имена" value="https://my.erahost.org/manager/billmgr?startpage=domain"/>
            <param name="Виртуальные серверы" value="https://my.erahost.org/manager/billmgr?startpage=vds"/>
        </dialog>
    </search>

    <search value="${property.domain}" regex="[^${property\.domain}]">
        <!-- Если диалог раньше вызывался, то самостоятельно присваиваем значение var.domain -->
        <var name="domain" value="${property.domain}"/>
    </search>

    <!-- Получаем URL в соответствии с выбором в диалоге -->
    <var name="url" value="${var.domain}/manager/billmgr"/>

    <request type="GET" url="${var.url}?pswd=${account.password}&amp;user=${account.login}" required="true" onError="exception.unavailable" charset="UTF-8">
        <search regex="action=Exit" required="true" onError="exception.login"/>
        <!-- В случае удачного получения баланса, сохраняем значение var.domain в property.domain (будет доступно при следующем обновлении) -->
        <property name="domain" value="${var.domain}"/>
    </request>

    <request type="GET" url="${var.url}?action=ShowBalance&amp;mid=contract" required="true" onError="exception.unavailable">
        <search start="Исходящий остаток" end="&lt;/td" required="true" onError="exception.login"><balance units="р"/></search>
    </request>
</provider>