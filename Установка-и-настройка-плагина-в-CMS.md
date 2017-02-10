Выполните следующие шаги для установки плагина в CMS DataLife Engine.
Эта инструкция актуальна для DataLife Engine версии 11.x

# 1. Установка необходимых библиотек.

Распакуйте архив с плагином и загрузите его содержимое в корневую папку веб-сервера.
Далее перейтиде по адресу `DOMEN/admin.php?mod=saperu` - для регистрации модуля.

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-1.jpg)

# 2. Настройка модуля "saperu".

Для настройки модуля воспользуйтесь разделом "Сторонние модули" - "saperu", доступным по адресу `DOMEN/admin.php?mod=saperu`

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-1.jpg)

Все настройки сводится к указаню своего идентификатора пользователя sape.ru в поле `_SAPE_USER` и выбору опций монитизации:
- Простые ссылки
- Контекстные ссылки
- Статьи
- Тизеры
- RTB

Для нормальной работы тизеров необходимо дополнительно выбрать имя файла показывающего картинки, указанный в настройках sape.ru (настроки площадки - тизеры - мся файла показывающего картинки).
При выборе имени файла - сам файл сгенерируется модулем самостоятельно.

Установка флага "режим отладки" приведёт к включению вывода отладочной иформации при выводе блоков, подробнее - http://help.sape.ru/sape/faq/270

# 3. Вставки блоков кода.

Для размещения блоков кода необходимо отредактировать шиблоны сайта, дописав в нужние места вызов компонентов модуля.
Для этого воспользуйтесь разделом "Управление шаблонами" - "Шаблоны сайта", доступным по адресу DOMEN/admin.php?mod=templates

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-2.jpg)

**Важно!** Для нормально работы модуля необходимо добавить счёт Sape.ru в тег `<HEAD>` сайта, Обычно, для этого необходимо отредактиорвать шаблон `main.tpl` и добавить `{include file="engine/modules/saperu/head.php"}` 

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-2-1.jpg)

Всего предусмотрено 6 типа блоков, поставляемых с saperu:

- _Размещение статей_. Отвечает за вывод анонсов статей, размещается кодом
Доступен для вставки в шаблон сайта как `{include file="engine/modules/saperu/articles.php?count=X"}`, где `count` - количество выводимых ссылок на статьи

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-3-1.jpg)

- _Контекстные ссылки_. Доступен для вставки в шаблон сайта как `{include file="engine/modules/saperu/context.php?data={DATA_CONTEXT}"}`, где `DATA_CONTEXT` - имя переменной, содержащей тело статьи

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-3-2.jpg)

- _Простые ссылки_. Отвечает за вывод обычных арендных ссылок.
Доступен для вставки в шаблон сайта как `{include file="engine/modules/saperu/links.php?count=X&block=0&orientation=0"}`, где `count` - количество выводимых ссылок, `block` - формат вывода (`0` - текст, `1` - блок), `orientation` - ориентация блока (`0` - вертикально, `1` - горизонтально)

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-3-3.jpg)

- _Размещение RTB блоков_. Отвечает за вывод RTB блоков. Разместите код блока с sape.RTB. Код для размещения формируется в разделе «RTB» - https://rtb.sape.ru/wm/

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-3-4.jpg)

- _Размещение тизеров_. Отвечает за вывод тизерных блоков. Доступен для вставки в шаблон сайта как `{include file="engine/modules/saperu/tizer.php?id=000"}`, где `id`- ID тизерного блока в системе sape.ru.

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-3-5.jpg)

- _Счётчик_. Доступен для вставки в шаблон сайта как `{include file="engine/modules/saperu/head.php"}`

![](https://raw.githubusercontent.com/sape-ru/client-code-dle/master/assets/screenshot-2-1.jpg)
