## Информация по установке и использованию
Для использования виджетов на своем сайте достаточно в нужное место в Html коде Вашего сайта добавить несколько строк кода и подключить нужные библиотеки.

**Необходимые скрипты:**

* jquery.min.js
* printThis.js
* delivery_widget.js
* delivery.locale-ru.js или delivery.locale-ua.js или delivery.locale-en.js

**Таблицы стилей:**

* delivery_widget.css или delivery_widget_red.css

Виджеты доступны на трех языках. В зависимости от подключенного файла скриптов: delivery.locale-ru.js, delivery.locale-ua.js, delivery.locale-en.js будет выведен виджет на русском, украинском или английском языках соответственно.

Также предоставлена возможность выбора одного из стилей, или возможность настройки собственного стиля. Для выбора настроенного стиля подключите один из файлов: delivery_widget.css или delivery_widget_red.css.

Пример использования локализации и применение разных стилей:

![delivery_widget.css+delivery.locale-en.js](http://s1.sendimage.me/FVRAABgw.png)

delivery_widget.css+delivery.locale-en.js

![delivery_widget_red.css+delivery.locale-ru.js](http://s1.sendimage.me/6TnRxBgy.png)

delivery_widget_red.css+delivery.locale-ru.js

Также можно воспользоваться редактором стилей и для формирования соответствующего стиля Вашего сайта. Доступ к редактору представлен по ссылке http://delivery-auto.com/ru-RU/Widget/CreateStyleSheet

## Виджет «Поиск квитанции»
Позволяет вывести актуальную информация относительно статуса, стоимости и направления перевозки, а также распечатать данную информацию или сохранить в pdf формате.

Для вывода виджета на свой сайт необходимо скопировать и вставить код, приведенный ниже, в разметку Вашего сайта.

    <link rel="stylesheet" href="css/delivery_widget.css" type="text/css" />
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.0.0/jquery.min.js"></script>
    <script type="text/javascript" src="js/delivery_widget.js"></script>
    <script type="text/javascript" src="js/delivery.locale-ru.js"></script>
    <script type="text/javascript" src="js/printThis.js"></script>
    <script type="text/javascript">
        $(function () { $('#search_receipt').delivery_search_receipt({ type: 'vertical_large' }); });
    </script>
    <div id="search_receipt"></div>
**Передаваемые параметры:**

* Type – string принимает значения vertical_small, horizontal_small, vertical_large, horizontal_large.

В зависимости от переданного параметра меняется внешний вид виджета.

![Передано значение виджета vertical_small](http://s1.sendimage.me/9xsdvBgG.png)

Передано значение виджета vertical_small.

![Передано значение виджета horizontal_small](http://s1.sendimage.me/Dpe1gBgH.png)

Передано значение виджета horizontal_small.

![Передано значение виджета vertical_large](http://s1.sendimage.me/k0vQXBgI.png)

Передано значение виджета vertical_large.

![Передано значение виджета horizontal_large](http://s1.sendimage.me/IXMM9BgJ.png)

Передано значение виджета horizontal_large.

![После ввода квитанции и нажатия на кнопку поиска выводится диалоговое окно](http://s1.sendimage.me/sN7EABhc.png)

После ввода квитанции и нажатия на кнопку поиска выводится диалоговое окно.

## Виджет «Трекинг квитанций»
Позволяет вывести временные и позиционные отметки, которые прошла квитанция. Для вывода виджета на свой сайт необходимо скопировать и вставить код приведенный ниже в разметку Вашего сайта.

    <link rel="stylesheet" href="css/delivery_widget.css" type="text/css" />
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.0.0/jquery.min.js"></script>
    <script type="text/javascript" src="js/delivery_widget.js"></script>
    <script type="text/javascript" src="js/delivery.locale-ru.js"></script>
    <script type="text/javascript"> 
        $(function () { $('#view_tracking').delivery_view_tracking({ rows: 7, type: 'vertical_small' }) });
    </script>
    <div id="view_tracking"></div>

**Передаваемые параметры:**
* Rows – int количетво строк выводмых на странце. 
* Type – string принимает значения vertical_small, horizontal_small, vertical_large, horizontal_large.

В зависимости от переданного параметра меняется внешний вид виджета.

![Передано значение виджета vertical_small](http://s1.sendimage.me/YLETZBh0.png)

Передано значение виджета vertical_small.

![Передано значение виджета horizontal_small](http://s1.sendimage.me/Pl4eUBh1.png)

Передано значение виджета horizontal_small.

![Передано значение виджета vertical_large](http://s1.sendimage.me/QrNb9Bh3.png)

Передано значение виджета vertical_large.

![Передано значение виджета horizontal_large.](http://s1.sendimage.me/45ow2Bh2.png)

Передано значение виджета horizontal_large.

![После ввода квитанции и нажатия на кнопку трекинга выводится диалоговое окно](http://s1.sendimage.me/GSvxPBh5.png)

После ввода квитанции и нажатия на кнопку трекинга выводится диалоговое окно.

## Виджет «Карта ближайших представительств»
Позволяет вывести ближайшие N представительств к переданным координатам или Ip адресу. Для вывода виджета на свой сайт необходимо скопировать и вставить код приведенный ниже в разметку Вашего сайта.

    <link rel="stylesheet" href="css/delivery_widget.css" type="text/css" />
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.0.0/jquery.min.js"></script>
    <script type="text/javascript" src="js/delivery_widget.js"></script>
    <script type="text/javascript" src="js/delivery.locale-ru.js"></script>
    <script type="text/javascript"> 
        $(function () { 
            $("#delivery_map").delivery_view_map({
                width: 800, 
                height: 400, 
                count: 15, 
                longitude: 48.33, 
                latitude: 30.22, 
                ip: '91.222.247.172' 
            }) 
        });
    </script>
    <div id="delivery_map"></div>

**Передаваемые параметры:**
* width – int ширина карты в пикселях.
* height – int высота карты в пикселях.
* count – int количество представительств на карте.
* longitude – double широта координаты.
* latitude – double долгота координаты. 
* ip – string ip адрес клиента. Не обязательный параметр, по адресу определяется широта и долгота пользователя.

![Внешний вид виджета](http://s1.sendimage.me/5FLeJBh4.png)

Внешний вид виджета.