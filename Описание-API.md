
## Индексный файл для машинного чтения.

Файл предназначен для получения ссылок на расписания заказанных каналов. Предоставляет сведения о заказанном списке каналов, дате последних изменений на канале определенной недели.
Запрос индексного файла производиться по ссылке:
<pre><code>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/index</code></pre>

Файл содержит:
* Список каналов заказчика,
* Даты обновления программы каналов <pre><code><update></code></pre> ,
* Ссылку на географию (зона вещания канала) <pre><code><geo-data></code></pre>,
* Ссылки на полные расписания каналов на определенную неделю <pre><code><href></code></pre>:
* Неделя расписания <pre><code><week></code></pre>
* Ссылку на логотип канала <pre><code><icon src></code></pre>

Пример:

<pre><code><geo-data>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/geodata/000000066</geo-data></code></pre>

<pre><code><broadcast-city></code></pre>

<pre><code><city id="0000204">Ростов-на-Дону</city></code></pre>

<pre><code><city id="0000238">Таганрог</city></code></pre>

<pre><code><city id="0000249">Тула</city></code></pre>

<pre><code></broadcast-city></code></pre>



**ВАЖНО! В файле может быть несколько блоков для одного канала. По одному блоку на каждую неделю расписания.**
Наглядная версия индексного файла со списком каналов и ссылкой на ТВ контента канала
<pre><code>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/indexhtml</code></pre>

## Получение расписания канала без использования индексного файла
Расписание телеканала доступно через GET запрос:
<pre><code>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/file/[ID_канала]</code></pre>

Пример:

<pre><code>http://xmldata.epgservice.ru/EPGService/hs/xmldata/OPERATOR/file/000000452</code></pre>

Программа на текущую неделю доступна по ссылке:
<pre><code>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/file/[id канала]
</code></pre>
Программа на конкретную неделю: нужно указать параметр "week" - начало недели (понедельник):
<pre><code>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/file/[id канала]?week=yyyy-mm-dd</code></pre>
(где dd - день, mm- месяц, yyyy – год).`

## География (зона вещания канала).


Пример:

<pre><code><geo-data>http://xmldata.epgservice.ru/EPGService/hs/xmldata/[ID_клиента]/geodata/000000066</geo-data></code></pre>

<pre><code><broadcast-city></code></pre>

<pre><code><city id="0000204">Ростов-на-Дону</city></code></pre>

<pre><code><city id="0000238">Таганрог</city></code></pre>

<pre><code><city id="0000249">Тула</city></code></pre>

<pre><code></broadcast-city></code></pre>

Запись свидетельствует о городах, в которых доступен канал.
В данном примере указано, что канал с id 000000066 доступен в городах: Ростов-на-Дону, Таганрог, Тула.