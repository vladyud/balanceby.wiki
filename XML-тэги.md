### Общие параметры для всех тэгов
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>required</td><td>Искать с заданной строки. Имеет более высокий приоритет, чем regex</td></tr>
<tr><td>value</td><td>Искать до указанной строки. Работает только совместно со start</td></tr>
<tr><td>var</td><td>Взять результат с заданным смещением</td></tr>
<tr><td>property</td><td>Разделить входящую строку с помощью указанного разделителя</td></tr>
<tr><td>encode</td><td>Заменить все найденные значения указанной строкой</td></tr>
<tr><td>function</td><td>Регуляное выражение для поиска</td></tr>
<tr><td>onError</td><td>Рузельтат - выбранная группа из регуляного выражения</td></tr>
<tr><td>onSuccess</td><td>Записать результат в переменную</td></tr>
</table>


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

    <search regex="&lt;Card[\s\S]*?&lt;/Card&gt;">
        <foreach>
            ...
        </foreach>
    </search>

    <search value="0,1,2,3,4,5,6,7,8,9,10,11" split="," function="index,${date.month}">
        <var name="month"/>
    </search>

    <search start="К оплате" end="руб" regex="value&quot;&gt;(.*)\s" group="1" required="true">
        <balance units="р" name="К оплате"/>
    </search>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

