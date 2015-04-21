# \<request\>, \<header\>, \<param\>
### Описание
Выполнить HTTP-запрос.
Возможно задать необходимые HTTP-заголовки и параметры (для POST). 
[Подробности](https://github.com/vladyud/balanceby/wiki/%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B-GET,-POST,-POST_MULTIPART,-PUT,-POST_DATA)

# \<search\>
### Описание
Поиск текста по подстроке или по регулярному выражению.
### Параметры
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>start</td><td>Искать с заданной строки. Тмеет более высокий приоритет, чем regex.</td></tr>
<tr><td>end</td><td>Искать до указанной строки. Работает только совместно со start.</td></tr>
<tr><td>offset</td><td>Взять результат с заданным смещением.</td></tr>
<tr><td>regex</td><td>Регуляное выражение. </td></tr>
<tr><td>число1[,число2,число3...]</td><td>Деление</td></tr>
<tr><td>число1[,число2,число3...]</td><td>Минимальное значение</td></tr>
<tr><td>число1[,число2,число3...]</td><td>Максимальное значение</td></tr>
<tr><td>индекс</td><td>Получение конкретного значения из результата выборки для регулярного выражения</td></tr>
<tr><td>ключ,hex|base64</td><td>Шифрование значения алгоритмом HmacSHA1 по заданному ключу и получение результата в HEX или BASE64</td></tr>
<tr><td>алгоритм,hex|base64</td><td>Шифрование значения заданным алгоритмом (MD5, SHA-1, SHA-256, SHA-512) и получение результата в HEX или BASE64</td></tr>
<tr><td>параметр,ключ,hex|base64</td><td>Шифрование значения (в base64) алгоритмом PKCS5 с параметром (в base64) и по заданному ключу (в base64) и получение результата в HEX или BASE64</td></tr>
</table>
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

# \<\>
### Описание

### Параметры

### Пример
        <callback name="GET_VALUE">
            <search value="${function.time} " regex="(\d{4})\s" group="1" var="value"/>
        </callback>

