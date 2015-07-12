### Общие параметры для всех элементов
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>required</td><td>Обязательный элемент. В случае невыполнения - onError (по умолчанию exception.parsing)</td></tr>
<tr><td>value</td><td>Вместо строки из родительского элемента использовать заданное значение</td></tr>
<tr><td>var</td><td>Записать результат в переменную</td></tr>
<tr><td>property</td><td>Записать результат в property (постоянное значение)</td></tr>
<tr><td>encode</td><td>Применить к результату заданное преобразование (toLowerCase, htmlRemove, escapedChars, base64, urlEncode, htmlDecode, md5)</td></tr>
<tr><td>function</td><td>Применить к результату заданную функцию.</td></tr>
<tr><td>onError</td><td>В случае ошибки - либо exception.XXX, либо callback.XXX</td></tr>
<tr><td>onSuccess</td><td>В случае удачного завершения - либо exception.XXX, либо callback.XXX</td></tr>
</table>
### Пример
    <var name="value" value="${result.2}" encode="toLowerCase"/>
###
    <balance units="р" encode="htmlDecode"/>
###
    <plan encode="htmlDecode"/>
###
    <param name="md5psw" value="${account.password}" encode="md5"/>

# \<provider\>
### Описание
Головной элемент.

Кроме всех тегов провайдера, содержит атрибуты *url* (будет доступен как ${provider.url}), *minAPI* и теги *preference* (для создания аккаунта) и *callback* (аналог процедур)

# \<request\>, \<header\>, \<param\>
### Описание
Выполнить HTTP-запрос.
Возможно добавить необходимые HTTP-заголовки и параметры (для POST). 
[Подробности](https://github.com/vladyud/balanceby/wiki/%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B-GET,-POST,-POST_MULTIPART,-PUT,-POST_DATA)

# \<search\>
### Описание
Поиск текста по подстроке или по регулярному выражению.
Если найдено несколько совпадений, то результат будет доступен в ${result.1}, ${result.N}.
Также, по массиву результата можно итерироваться с помощью \<foreach\>
### Параметры
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>start</td><td>Искать с заданной строки. Имеет более высокий приоритет, чем regex</td></tr>
<tr><td>end</td><td>Искать до указанной строки. Работает только совместно со start</td></tr>
<tr><td>offset</td><td>Взять результат с заданным смещением</td></tr>
<tr><td>split</td><td>Разделить входящую строку с помощью указанного разделителя</td></tr>
<tr><td>replace</td><td>Заменить все найденные значения указанной строкой</td></tr>
<tr><td>regex</td><td>Регуляное выражение для поиска</td></tr>
<tr><td>group</td><td>Рузельтат - выбранная группа из регуляного выражения</td></tr>
<tr><td>var</td><td>Записать результат в переменную</td></tr>
</table>
### Пример
    <search regex="\{&quot;sessionKey&quot;:&quot;([^&quot;]*)&quot;\}" group="1" required="true"
                onError="exception.login" var="sessionHashKey">
        <cookie name="lk.rt.ru:sessionHashKey"/>
    </search>
###
    <search regex="&lt;Card[\s\S]*?&lt;/Card&gt;">
        <foreach>
            ...
        </foreach>
    </search>
###
    <search value="0,1,2,3,4,5,6,7,8,9,10,11" split="," function="index,${date.month}">
        <var name="month"/>
    </search>
###
    <search start="К оплате" end="руб" regex="value&quot;&gt;(.*)\s" group="1" required="true">
        <balance units="р" name="К оплате"/>
    </search>

# \<balance\>
### Описание
Добавить/обновить баланс.<br>
Из значения удаляются все html-элементы и пробелы (для числовых балансов).<br>

### Параметры
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>value</td><td>Искать с заданной строки. Имеет более высокий приоритет, чем regex</td></tr>
<tr><td>units</td><td>Искать до указанной строки. Работает только совместно со start</td></tr>
<tr><td>type</td><td>Взять результат с заданным смещением</td></tr>
<tr><td>name</td><td>Разделить входящую строку с помощью указанного разделителя</td></tr>
<tr><td>id</td><td>Заменить все найденные значения указанной строкой</td></tr>
<tr><td>fractional</td><td>Регуляное выражение для поиска</td></tr>
<tr><td>negative</td><td>Рузельтат - выбранная группа из регуляного выражения</td></tr>
<tr><td>index</td><td>Рузельтат - выбранная группа из регуляного выражения</td></tr>
</table>
### Пример
    <search regex="\{&quot;sessionKey&quot;:&quot;([^&quot;]*)&quot;\}" group="1" required="true"
                onError="exception.login" var="sessionHashKey">
        <cookie name="lk.rt.ru:sessionHashKey"/>
    </search>
###
    <search regex="&lt;Card[\s\S]*?&lt;/Card&gt;">
        <foreach>
            ...
        </foreach>
    </search>
###
    <search value="0,1,2,3,4,5,6,7,8,9,10,11" split="," function="index,${date.month}">
        <var name="month"/>
    </search>
###
    <search start="К оплате" end="руб" regex="value&quot;&gt;(.*)\s" group="1" required="true">
        <balance units="р" name="К оплате"/>
    </search>

# \<plan\>
### Описание
Задать тарифный план. Отображается под именем аккаунта. Из значения удаляются все HTML-элементы.
### Пример
    <search start="Тарифный план" end="&lt;tr" regex="&lt;td.*">
        <plan/>
    </search>
###
    <plan value="+${phone.country} ${phone.code} ${phone.number}"/>

# \<var\>
### Описание
Создать переменную. Значение хранится только в текущей сессии. Видимость переменной не ограничивается текущим XML-элементом. Доступ к значению осуществляется с помощью ${var.NAME}
### Параметры
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>name</td><td>Имя переменной</td></tr>
<tr><td>value</td><td>Значение. Если отсутствует - используется результат из родительского элемента</td></tr>
</table>
### Пример
    <var name="url" value="${provider.url}/v1/cgi/bsi.dll"/>
    <request type="GET" url="${var.url}?T=RT_2Auth.BF" required="true" charset="CP1251">
###
    <var name="totalTraffic" value="4096" function="add,1024"/>

# \<property\>
### Описание
Сохранить постоянное значение. Хранится в базе данных и привязанно к текущему аккаунту. Доступ к значению осуществляется с помощью ${property.NAME}
### Параметры
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>name</td><td>Имя значения</td></tr>
<tr><td>value</td><td>Значение. Если отсутствует - используется результат из родительского элемента</td></tr>
</table>
### Пример
    <property name="counter" value="${var.counter}"/>

# \<table\>
### Описание

### Параметры

### Пример

# \<foreach\>
### Описание

### Параметры

### Пример

# \<continue\>
### Описание

### Параметры

### Пример

# \<return\>
### Описание

### Параметры

### Пример

# \<json\>
### Описание

### Параметры

### Пример

# \<cookie\>
### Описание

### Параметры

### Пример

# \<attribute\>
### Описание

### Параметры

### Пример

# \<callback\>
### Описание

### Параметры

### Пример

# \<execute\>
### Описание

### Параметры

### Пример

# \<sleep\>
### Описание

### Параметры

### Пример

# \<toast\>
### Описание

### Параметры

### Пример