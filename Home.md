# Виджеты «Delivery-Auto»
## Информация по установке и использованию
Для использования виджетов на своем сайте достаточно в нужное место в Html коде Вашего сайта добавить несколько строк кода и подключить нужные библиотеки.

**Необходимые скрипты:**

jquery.min.js, printThis.js, delivery_widget.js, (delivery.locale-ru.js или delivery.locale-ua.js или delivery.locale-en.js)

**Таблицы стилей:**

delivery_widget.css или delivery_widget_red.css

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

`<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.0.0/jquery.min.js"></script> <script src="http://www.delivery-auto.com/Scripts/printThis.js"></script> <script src="http://www.delivery-auto.com/Scripts/delivery_widget/delivery_search_receipt.js"></script> <script src="http://www.delivery-auto.com/Scripts/delivery_widget/delivery.locale-ru.js"></script> <link href="http://www.delivery-auto.com/Content/delivery_widget/delivery_widget.css" rel="stylesheet" /> <script type="text/javascript"> $(function () { $('#search_receipt').delivery_search_receipt({ type: 'vertical_small' }); }); </script> <div id="search_receipt"></div>`