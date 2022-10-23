# Документация GyverPortal v3
- **Эта страница** - список всех функций и методов библиотеки. Подробную информацию по использованию смотри на остальных страницах
- **Оглавление** ищи *справа* на полной версии сайта и *снизу* на мобильной
- **Примеры** есть [в папке](https://github.com/GyverLibs/GyverPortal/tree/main/examples/demos) с библиотекой
- **Документация в разработке, информация постепенно добавляется**

[![Foo](https://img.shields.io/badge/ENGLISH-VERSION-blueviolet.svg?style=flat-square)](https://github-com.translate.goog/GyverLibs/GyverPortal/wiki?_x_tr_sl=ru&_x_tr_tl=en)

## Конструктор GP
<details>
<summary>Система</summary>

```cpp
// ======== СОЗДАНИЕ СТРАНИЦЫ ========
GP.BUILD_BEGIN();                   // начать построение (начальный HTML код), ширина колонки 350px
GP.BUILD_BEGIN(ширина);             // + ширина колонки (int) в px

GP.BUILD_BEGIN_FILE();              // то же самое, но файл скриптов скачается из памяти (/gp_data/scripts.js)
GP.BUILD_BEGIN_FILE(ширина);        // + ширина колонки (int) в px

GP.BUILD_END();                     // завершить построение (завершающий HTML код)

// =============== ТЕМА ==============
GP.THEME(тема);                     // установить тему из памяти прошивки (GP_LIGHT, GP_DARK)
GP.THEME_FILE(имя);                 // установить тему из файла, файл класть в /gp_data/, файл указывать без расширения (напр. "GP_DARK")

// =========== AJAX UPDATE ===========
GP.UPDATE(список);                  // обновление. Передать список компонентов через запятую без пробелов
GP.UPDATE(список, период);          // + период обновления в мс (умолч. 1000)

// =========== JQUERY UPD ===========
GP.JQ_SUPPORT();                        // поддержка jquery. Файл скачается с https://code.jquery.com/
GP.JQ_SUPPORT_FILE();                   // поддержка jquery, файл скачается из памяти (/gp_data/jquery.js)
GP.JQ_UPDATE_BEGIN();                   // начать обновляемый блок с периодом 1 секунда (один на страницу!)
GP.JQ_UPDATE_BEGIN(период);             // + период обновления в мс
GP.JQ_UPDATE_BEGIN(период, задержка);   // + задержка клика (умолч. 100мс)
GP.JQ_UPDATE_END();                     // закончить обновляемый блок

// ============== RELOAD =============
GP.RELOAD(имя);                     // скрытый блок перезагрузки страницы. Добавь его имя в UPDATE и ответь 1 на update, чтобы обновить страницу

// =============== MISC==============
void setReloadTimeout(int tout);    // задержка перезагрузки страницы для SELECT и BUTTON при включенном rel
```
</details>

<details>
<summary>Форматирование и дизайн</summary>

```cpp
// ========== ФОРМАТИРОВАНИЕ =========
GP.BREAK();                         // перенести строку
GP.HR();                            // горизонтальная линия-разделитель

// =============== СЕТКА ==============
GP.GRID_BEGIN();                    // начать сборку BLOCK блоков по горизонтальной сетке
GP.GRID_END();                      // завершить
GP.GRID_RESPONSIVE(ширина);         // располагать блоки по вертикали, если ширина меньше указанной. int, в пикселях (например 700). Указывать ПОСЛЕ GP.THEME()!!!

// ============== СПОЙЛЕР =============
GP.SPOILER_BEGIN(текст);            // начать спойлер
GP.SPOILER_BEGIN(текст, цвет);      // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.SPOILER_END();                   // завершить спойлер

// =============== БЛОК ==============
GP.BLOCK_BEGIN();                           // начать отрисовку блока (объединение компонентов по вертикали)
GP.BLOCK_BEGIN(ширина);                     // + ширина строкой "100px", "25%" и так далее (умолч. 100%)

GP.BLOCK_TAB_BEGIN(текст);                  // блок с подписью на плашке
GP.BLOCK_TAB_BEGIN(текст, ширина);          // + ширина строкой "100px", "25%" и так далее (умолч. 100%)
GP.BLOCK_TAB_BEGIN(текст, ширина, цвет);    // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")

GP.BLOCK_THIN_BEGIN();                      // блок без подложки
GP.BLOCK_THIN_BEGIN(ширина);                // + ширина строкой "100px", "25%" и так далее (умолч. 100%)

GP.BLOCK_THIN_TAB_BEGIN(текст);             // блок с подписью на плашке
GP.BLOCK_THIN_TAB_BEGIN(текст, ширина);     // + ширина строкой "100px", "25%" и так далее (умолч. 100%)

GP.BLOCK_END();                             // завершить отрисовку блока (любого выше)

// =========== ОБЪЕДИНЕНИЕ ==========
GP.BOX_BEGIN();                     // начать объединение компонентов по горизонтали
GP.BOX_BEGIN(выравнивание);         // + выравнивание (GP_CENTER, GP_LEFT, GP_RIGHT, GP_EDGES), умолч. GP_EDGES
GP.BOX_BEGIN(выравнивание, ширина); // + ширина строкой "100px", "25%" и так далее (умолч. 100%)
GP.BOX_END();                       // завершить объединение

// ============ НАВИГАЦИЯ ===========
GP.NAV_TABS_LINKS(список адресов, список подписей);         // блок с кнопками-ссылками
GP.NAV_TABS_LINKS(список адресов, список подписей, цвет);   // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")

GP.NAV_TABS(список);                // автоматическая панель динамической навигации, передать список вкладок
GP.NAV_TABS(список, цвет);          // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.NAV_BLOCK_BEGIN();               // начало вкладки навигации
GP.NAV_BLOCK_END();                 // конец вкладки навигации

GP.NAV_TABS_M(имя, список);         // ручная панель динамической навигации, передать имя и список вкладок
GP.NAV_TABS_M(имя, список, цвет);   // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.NAV_BLOCK_BEGIN(имя, номер);     // начало вкладки навигации. Имя должно совпадать с именем панели, номера по порядку с 0 (0, 1, 2..)
GP.NAV_BLOCK_END();                 // конец вкладки навигации

// ============ ПОДПИСИ =============
GP.TITLE(текст);                    // заголовок
GP.TITLE(текст, имя);               // + имя компонента (для update())

GP.LABEL(текст);                    // подпись (для кнопок, полей, чекбоксов итд)
GP.LABEL(текст, имя);               // + имя компонента (для update())

GP.SPAN(текст);                     // просто текст
GP.SPAN(текст, выравнивание);       // + выравнивание строкой "center", "right", "left", "justify" (оставь пустым "" чтобы было по центру)
GP.SPAN(текст, выравнивание, имя);  // + имя компонента (для update())

GP.LABEL_BLOCK(текст);              // яркий текстовый лейбл
GP.LABEL_BLOCK(текст, имя);         // + имя компонента (для update())
GP.LABEL_BLOCK(текст, имя, цвет);   // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")

GP.HINT(имя, текст);                // всплывающая подсказка с текстом "текст" для элемента "имя". Вызывать после добавления компонента

// ============= ИКОНКИ =============
GP.ICON_SUPPORT();                  // добавить поддержку иконок FontAwesome (требуется подключение к Интренет)
String GP.ICON(имя);                // вставка иконки FontAwesome. Имена - https://fontawesome.com/v4/icons/ , указывать без "fa", например "cloud"
String GP.ICON(имя, размер);        // + размер (int) в пикселях

String GP.ICON_FILE(uri, размер);   // отобразить иконку из файла SPIFFS (должнен быть настроен download), размер int в px
```
</details>

<details>
<summary>Компоненты. Popup</summary>

```cpp
// ============= POP UP =============
GP.ALERT(имя);                      // всплывающее окно предупреждения. Ответь на update текстом, он будет отображён
GP.ALERT(имя, период);              // + период обновления в мс (умолч. 1000)
GP.ALERT(имя, текст);               // Ответь на update цифрой 1, будет отображён текст
GP.ALERT(имя, текст, период);       // + период обновления в мс (умолч. 1000)

GP.PROMPT(имя);                     // всплывающее окно с полем вводом текста. Ответь на update текстом, он будет отображён
GP.PROMPT(имя, период);             // + период обновления в мс (умолч. 1000)
GP.PROMPT(имя, текст);              // Ответь на update цифрой 1, будет отображён текст
GP.PROMPT(имя, текст, период);      // + период обновления в мс (умолч. 1000)

GP.CONFIRM(имя);                    // всплывающее окно с кнопкой ДА и ОТМЕНА. Ответь на update текстом, он будет отображён
GP.CONFIRM(имя, период);            // + период обновления в мс (умолч. 1000)
GP.CONFIRM(имя, текст);             // Ответь на update цифрой 1, будет отображён текст
GP.CONFIRM(имя, текст, период);     // + период обновления в мс (умолч. 1000)
```
</details>

<details>
<summary>Компоненты. Ввод-вывод текста</summary>

```cpp
// ============== ВВОД ==============
GP.NUMBER(имя, подсказка, число);                   // поле ввода числа, int
GP.NUMBER(имя, подсказка, число, ширина);           // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.NUMBER(имя, подсказка, число, ширина, откл);     // + режим "только чтение" - true, по умолч false

GP.NUMBER_F(имя, подсказка, число);                         // поле ввода числа, float
GP.NUMBER_F(имя, подсказка, число, знаков);                 // + кол-во знаков после запятой (умолч. 2)
GP.NUMBER_F(имя, подсказка, число, знаков, ширина);         // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.NUMBER_F(имя, подсказка, число, знаков, ширина, откл);   // + режим "только чтение" - true, по умолч false

GP.TEXT(имя);                                   // поле ввода текста
GP.TEXT(имя, подсказка);                        // + подсказка
GP.TEXT(имя, подсказка, текст);                 // + текст
GP.TEXT(имя, подсказка, текст, ширина);         // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.TEXT(имя, подсказка, текст, ширина, откл);   // + режим "только чтение" - true, по умолч false

GP.PASS(имя);                               // поле ввода пароля
GP.PASS(имя, подсказка);                    // подсказка
GP.PASS(имя, подсказка, текст);             // + текст
GP.PASS(имя, подсказка, текст, ширина);     // + ширина строкой "100px", "25%" и так далее (умолч 90%)

GP.AREA(имя);                               // большое поле для ввода текста
GP.AREA(имя, высота);                       // + высота в количестве строк (умолч. 1)
GP.AREA(имя, высота, текст);                // + отображаемый текст
GP.AREA(имя, высота, текст, откл);          // + режим "только чтение" - true, по умолч false

// =============== LOG ==============
GP.AREA_LOG();                      // окно лога
GP.AREA_LOG(строк);                 // + кол-во строк (умолч. 5)
GP.AREA_LOG(строк, период);         // + период обновления, мс (умолч. 1000)

GP.AREA_LOG(лог);                   // окно лога ручное. Передать объект GPlog
GP.AREA_LOG(лог, строк);            // + кол-во строк (умолч. 5)
GP.AREA_LOG(лог, строк, период);    // + период обновления, мс (умолч. 1000)
```
</details>

<details>
<summary>Компоненты. Форма</summary>

```cpp
// ============= ФОРМА ==============
GP.FORM_BEGIN(имя);                 // начать форму с именем (имя)
GP.FORM_END();                      // завершить форму
GP.SUBMIT(текст);                   // кнопка отправки формы
GP.SUBMIT(текст, цвет);             // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.HIDDEN(имя, значение);           // скрытый элемент

GP.FORM_SUBMIT(имя, текст);         // пустая форма с кнопкой submit
GP.FORM_SUBMIT(имя, текст, цвет);   // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")

GP.FORM_SUBMIT(имя, текст, имя hidden, значение hidden);        // пустая форма с кнопкой submit и HIDDEN компонентом
GP.FORM_SUBMIT(имя, текст, имя hidden, значение hidden, цвет);  // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
```
</details>

<details>
<summary>Компоненты. Файлы</summary>

```cpp
// ============= ФАЙЛЫ =============
GP.FILE_UPLOAD(имя);                    // кнопка для загрузки файла (файлов) на сервер
GP.FILE_UPLOAD(имя, текст);             // + текст на кнопке
GP.FILE_UPLOAD(имя, текст, расширения); // + разрешённые для загрузки типы данных (см тут https://www.w3schools.com/tags/att_input_accept.asp)

GP.FOLDER_UPLOAD(имя);              // кнопка для загрузки папки с файлами на сервер. Название файла будет содержать полный путь в указанной папке
GP.FOLDER_UPLOAD(имя, текст);       // + текст на кнопке

GP.OTA_FIRMWARE();                  // загрузка файла прошивки для обновления
GP.OTA_FIRMWARE(текст);             // + текст на кнопке

GP.OTA_FILESYSTEM();                // загрузка файла файловой системы для обновления
GP.OTA_FILESYSTEM(текст);           // + текст на кнопке

GP.IMAGE(ссылка);                   // картинка. Указать ссылку на файл в памяти
GP.IMAGE(ссылка, ширина);           // + ширина строкой "100px", "25%" и так далее (умолч "", т.е. авто)

GP.VIDEO(ссылка);                   // видео. Указать ссылку на файл в памяти
GP.VIDEO(ссылка, ширина);           // + ширина строкой "100px", "25%" и так далее (умолч "", т.е. авто)

GP.EMBED(ссылка);                   // текст. Указать ссылку на файл в памяти
GP.EMBED(ссылка, ширина);           // + ширина строкой "100px", "25%" и так далее (умолч "", т.е. авто)
```
</details>

<details>
<summary>Компоненты. Кнопки</summary>

```cpp
// ============= КНОПКА =============
GP.BUTTON(имя, текст);                      // кнопка
GP.BUTTON(имя, текст, id);                  // + id компонента, данные с которого кнопка отправит данные по click
GP.BUTTON(имя, текст, id, цвет);            // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.BUTTON(имя, текст, id, цвет, ширина);    // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.BUTTON(имя, текст, id, цвет, ширина, откл);            // + отключить кнопку (bool)
GP.BUTTON(имя, текст, id, цвет, ширина, откл, перезагр);  // + перезагрузка страницы после клика (bool)

GP.BUTTON_MINI(имя, текст);                     // мини кнопка
GP.BUTTON_MINI(имя, текст, id);                 // + id компонента, данные с которого кнопка отправит данные по click
GP.BUTTON_MINI(имя, текст, id, цвет);           // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.BUTTON_MINI(имя, текст, id, цвет, ширина);   // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.BUTTON_MINI(имя, текст, id, цвет, ширина, откл);            // + отключить кнопку (bool)
GP.BUTTON_MINI(имя, текст, id, цвет, ширина, откл, перезагр);  // + перезагрузка страницы после клика (bool)

// ========= КНОПКА-ССЫЛКА =========
GP.BUTTON_LINK(ссылка, текст);                  // кнопка-ссылка для навигации по сайту
GP.BUTTON_LINK(ссылка, текст, цвет);            // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.BUTTON_LINK(ссылка, текст, цвет, ширина);    // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.BUTTON_LINK(ссылка, текст, цвет, ширина, имя);    // + сигнал click перед переходом по ссылке на указанное имя

GP.BUTTON_MINI_LINK(ссылка, текст);                 // мини кнопка-ссылка для навигации по сайту
GP.BUTTON_MINI_LINK(ссылка, текст, цвет);           // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.BUTTON_MINI_LINK(ссылка, текст, цвет, ширина);   // + ширина строкой "100px", "25%" и так далее (умолч 90%)
GP.BUTTON_MINI_LINK(ссылка, текст, цвет, ширина, имя);  // + сигнал click перед переходом по ссылке на указанное имя

// ========= КНОПКА-СКАЧКА =========
GP.BUTTON_DOWNLOAD(ссылка, текст);                      // кнопка для скачивания файла
GP.BUTTON_DOWNLOAD(ссылка, текст, цвет);                // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.BUTTON_DOWNLOAD(ссылка, текст, цвет, ширина);        // + ширина строкой "100px", "25%" и так далее (умолч 90%)

GP.BUTTON_MINI_DOWNLOAD(ссылка, текст);                 // мини кнопка для скачивания файла
GP.BUTTON_MINI_DOWNLOAD(ссылка, текст, цвет);           // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.BUTTON_MINI_DOWNLOAD(ссылка, текст, цвет, ширина);   // + ширина строкой "100px", "25%" и так далее (умолч 90%)
```
</details>

<details>
<summary>Компоненты. Индикаторы и выключатели</summary>

```cpp
// ========== ИНДИКАТОРЫ ============
GP.LED(имя);                        // зелёный - вкл, красный - выкл
GP.LED(имя, состояние);             // + состояние (bool)

GP.LED_GREEN(имя);                  // зелёный - вкл, чёрный - выкл
GP.LED_GREEN(имя, состояние);       // + состояние (bool)

GP.LED_RED(имя);                    // красный - вкл, чёрный - выкл
GP.LED_RED(имя, состояние);         // + состояние (bool)

// =========== ВЫКЛЮЧАТЕЛИ ===========
GP.CHECK(имя);                      // чекбокс, умолч. выключен
GP.CHECK(имя, состояние);           // + состояние
GP.CHECK(имя, состояние, откл);     // + режим "только чтение" - true, по умолч false

GP.SWITCH(имя);                     // выключатель, умолч. выключен
GP.SWITCH(имя, состояние);          // + состояние
GP.SWITCH(имя, состояние, откл);    // + режим "только чтение" - true, по умолч false
```
</details>

<details>
<summary>Компоненты. Выбор и настройка</summary>

```cpp
// ============ ДАТА-ВРЕМЯ ===========
GP.DATE(имя);                       // ввод даты
GP.DATE(имя, GPdate);               // + значение
GP.DATE(имя, GPdate, откл);         // + режим "только чтение" - true, по умолч false

GP.TIME(имя);                       // ввод времени
GP.TIME(имя, GPtime);               // + значение
GP.TIME(имя, GPtime, откл);         // + режим "только чтение" - true, по умолч false

// =============== ЦВЕТ ===============
GP.COLOR(имя);                      // выбор цвета, умолч. чёрный
GP.COLOR(имя, число);               // выбор цвета
GP.COLOR(имя, число, откл);         // + режим "только чтение" - true, по умолч false

// ============== ВЫБОР ==============
GP.SELECT(имя, список);                             // селектор (дропбокс)
GP.SELECT(имя, список, активный);                   // + текущий активный пункт (int)
GP.SELECT(имя, список, активный, нумерация);        // + текущий активный пункт (int)
GP.SELECT(имя, список, активный, нумерация, откл);  // + режим "только чтение" - true, по умолч false
GP.SELECT(имя, список, активный, нумерация, откл, перезагр);  // + (bool) перезагрузка страницы после выбора пункта

// Здесь список:
// - Строка любого формата, пункты разделены запятой: "пункт1,пункт2,пункт3"
// - Массив String[], последняя строка должна быть пустой!
// - Массив char**, последняя строка должна быть пустой! (напр. char* names[] = {"p1", "p2", ""})

// ============== СЛАЙДЕР ==============
GP.SLIDER(имя);
GP.SLIDER(имя, значение);                                       // слайдер 0..100
GP.SLIDER(имя, значение, мин, макс);                            // слайдер с шагом 1
GP.SLIDER(имя, значение, мин, макс, шаг);                       // + шаг
GP.SLIDER(имя, значение, мин, макс, шаг, знаков);               // + кол-во знаков после запятой (умолч. 0)
GP.SLIDER(имя, значение, мин, макс, шаг, знаков, цвет);         // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.SLIDER(имя, значение, мин, макс, шаг, знаков, цвет, откл);   // + режим "только чтение" - true, по умолч false

// ============== СПИННЕР ==============
GP.SPINNER(имя); 
GP.SPINNER(имя, значение);                                      // спиннер, значение поддерживает float
GP.SPINNER(имя, значение, мин, макс);                           // + минимум максимум, поддерживает float
GP.SPINNER(имя, значение, мин, макс, шаг);                      // + шаг (умолч. 1), поддерживает float
GP.SPINNER(имя, значение, мин, макс, шаг, знаков);              // + кол-во знаков после запятой (умолч. 0)
GP.SPINNER(имя, значение, мин, макс, шаг, знаков, цвет);        // + цвет из списка (умолч. GP_GREEN) или цвет в формате PSTR("#rrggbb")
GP.SPINNER(имя, значение, мин, макс, шаг, знаков, цвет, ширина);// + ширина строкой "100px", "25%" и так далее (умолч 80px)
```
</details>

<details>
<summary>Компоненты. Графики</summary>

```cpp
// ============== ГРАФИКИ ==============
// лёгкий статичный график без масштаба
GP.PLOT<к-во осей, к-во данных>(имя, подписи, данные int16_t, int dec = 0, int height = 400);
GP.PLOT_DARK<к-во осей, к-во данных>(имя, подписи, данные int16_t, int dec = 0, int height = 400);

// статичный график с масштабом и привязкой ко времени
GP.PLOT_STOCK<к-во осей, к-во данных>(имя, подписи, массив времён, массив данных, int dec = 0, int height = 400, bool local = 0);
GP.PLOT_STOCK_DARK<к-во осей, к-во данных>(имя, подписи, массив времён, массив данных, int dec = 0, int height = 400, bool local = 0);

// динамический график, вызывает update
GP.AJAX_PLOT(имя, к-во осей, к-во точек по Х, период update, int height = 400, bool local = 0);
GP.AJAX_PLOT_DARK(имя, к-во осей, к-во точек по Х, период update, int height = 400, bool local = 0);
```
</details>

<details>
<summary>Custom</summary>

```cpp
// ============== КАСТОМ ==============
GP.PAGE_BEGIN();                    // начальный HTML код
GP.PAGE_BEGIN(ширина);              // + ширина колонки (int) в px (умолч. 350)

GP.BUILD_BEGIN_FILE();              // начальный HTML код, но скрипты берутся из FS памяти
GP.BUILD_BEGIN_FILE(ширина);        // + ширина колонки (int) в px (умолч. 350)

GP.PAGE_BLOCK_BEGIN()               // центральный div блок
GP.PAGE_BLOCK_END()                 // центральный div блок
GP.PAGE_END();                      // завершающий HTML код
GP.JS_TOP();                        // верхний блок JS скриптов (для кликов, слайдеров и т.д.)
GP.JS_TOP_FILE();                   // файл скриптов скачается из памяти (/gp_data/scripts.js)
GP.JS_BOTTOM();                     // нижний блок JS скриптов (для кликов, слайдеров и т.д.)

GP.SEND(код);                       // добавить свой код на страницу ("строка", F("строка"), String)
GP.SEND_P(pgm код);                 // добавить свой код на страницу (PGM_P, PROGMEM)
```
</details>

<details>
<summary>Константы</summary>

```cpp
// =============== ЦВЕТА ==============
// цвет с постфиксом _B - яркий
GP_RED
GP_RED_B
GP_PINK
GP_PINK_B
GP_VIOL
GP_VIOL_B
GP_BLUE
GP_BLUE_B
GP_CYAN
GP_CYAN_B
GP_GREEN
GP_GREEN_B
GP_YELLOW
GP_ORANGE
GP_ORANGE_B
GP_GRAY
GP_BLACK
```
</details>

<details>
<summary>Макросы</summary>

```cpp
GP_MAKE_FORM(act, subm, args);

GP_MAKE_GRID(args);

GP_MAKE_BOX(args);
GP_MAKE_BOX(align, args);
GP_MAKE_BOX(align, width, args);

GP_MAKE_BLOCK(args);
GP_MAKE_BLOCK(width, args);

GP_MAKE_BLOCK_TAB(text, args);
GP_MAKE_BLOCK_TAB(text, width, args);
GP_MAKE_BLOCK_TAB(text, width, style, args);

GP_MAKE_BLOCK_THIN(args);
GP_MAKE_BLOCK_THIN(width, args);
GP_MAKE_BLOCK_THIN_TAB(text, args);
GP_MAKE_BLOCK_THIN_TAB(text, width, args);

GP_MAKE_JQ_UPDATE(name, args);
GP_MAKE_JQ_UPDATE(name, prd, args);

GP_MAKE_NAV_BLOCK(args);
GP_MAKE_NAV_BLOCK(name, pos, args);

GP_MAKE_SPOILER(txt, args);
GP_MAKE_SPOILER(txt, style, args);
```
</details>

## Класс GyverPortal
<details>
<summary>Система</summary>

```cpp
// =============== СИСТЕМА ==============
void start();                   // запустить портал
void start("host");             // запуск с поддержкой mDNS, указать адрес (см. доку).
void start("host", port);       // запуск с поддержкой mDNS и указанием порта. Если mDNS не нужен - передай ""

void stop();                    // остановить портал// показать свою страницу
bool state();                   // проверить, запущен ли портал

void setBufferSize(int sz);     // задать размер буфера страницы, байт (умолч. 1000)

// ============ АВТОРИЗАЦИЯ ============
void enableAuth(char* login, char* pass);   // включить авторизацию по логину-паролю
void disableAuth();                         // отключить авторизацию

// ================ OTA ================
void enableOTA();                       // подключить OTA обновление по адресу /ota_update
void enableOTA(login, pass);            // + авторизация

// =============== ATTACH ==============
void attachBuild(func());               // подключить функцию-билдер страницы
void attachBuild(func(GyverPortal&));   // + передача объекта (см. Локальный портал)
void detachBuild();                     // отключить

void attach(func());                    // подключить функцию-обработчик действия
void attach(func(GyverPortal&));        // + передача объекта (см. Локальный портал)
void detach();                          // отключить

// =============== TICK ==============
bool tick();            // тикер портала. Вернёт true, если портал запущен

// =============== UPLOAD ==============
void uploadMode(bool m);        // вкл/выкл поддержку загрузки файлов (по умолч. вкл)
bool upload();                  // вернёт true, если был запрос на загрузку файла
bool upload(имя);               // вернёт true, если был запрос на загрузку файла с указанной кнопки
void saveFile(File file);       // установить файл для загрузки
void saveFile(имя);             // установить файл для загрузки
bool uploadEnd();               // вернёт true, если загрузка файла завершена
bool uploadAbort();             // вернёт true, если загрузка файла прервана
String& uploadName();           // имя формы загрузки файла
String& fileName();             // имя файла при загрузке
void uploadAuto(bool mode);     // автоматическая загрузка файла по uri (по умолч. выкл, false)

// ============== DOWNLOAD ==============
void downloadMode(bool m);      // вкл/выкл поддержку скачивания файлов (по умолч. вкл)
bool download();                // вернёт true, если был запрос на скачивание файла
void sendFile(File file);       // отправить файл
void sendFile(имя);             // отправить файл
void downloadAuto(bool mode);   // автоматическое скачивание файла по uri (по умолч. выкл, false)

// ============= IP REMOTE CLIENT ============
IPAddress clientIP();                               // вернёт IP адрес клиента
bool clientFromNet(IPAddress NetIP, uint8_t mask);  // вернёт true, если IP адрес клиента принадлежит указанной сети

// ================= ВЕБ-ЛОГ =================
GPlog();                    // пустой конструктор
GPlog(const char* name);    // задать имя
void start(int n = 64);     // запустить
void stop();                // остановить
bool state();               // лог запущен
void write(uint8_t n);      // записать байт
void print();               // отправить любые данные
void println();             // отправить любые данные
char* read();               // прочитать char*
void clear();               // очистить
bool available();           // есть данные для чтения

// ========== СПИСОК АВТООБНОВЛЕНИЯ ==========
list.init(количество);                  // инициализировать список, указать количество
list.clear();                           // очистить список
list.add(адрес, имя, тип);              // добавить переменную, указать имя компонента и тип
list.add(адрес, имя формы, имя, тип);   // добавить переменную, ИМЯ ФОРМЫ, указать имя компонента и тип

// типы для списка
T_CSTR      - массив char
T_STRING    - строка String
T_TIME      - время типа GPtime
T_DATE      - дата типа GPdate
T_CHECK     - boolean, для чекбокса
T_BYTE      - целое 1 байт
T_INT       - целое 4 байта
T_FLOAT     - float
T_COLOR     - целое 4 байта, для цвета

// ============ ПУБЛИЧНЫЕ ОБЪЕКТЫ ============
File file;
GPlist list;
GPlog log;
ESP8266HTTPUpdateServer/HTTPUpdateServer httpUpdater;
ESP8266WebServer/WebServer server;

// ========== ДЕФАЙНЫ НАСТРОЕК ==========
// объявлять ДО ПОДКЛЮЧЕНИЯ БИБЛИОТЕКИ GyverPortal
#define GP_NO_MDNS          // убрать поддержку mDNS из библиотеки (вход по хосту в браузере)
#define GP_NO_DNS           // убрать поддержку DNS из библиотеки (для режима работы как точка доступа)
#define GP_NO_OTA           // убрать поддержку OTA обновления прошивки
#define GP_NO_UPLOAD        // убрать поддержку загрузки файлов на сервер
#define GP_NO_DOWNLOAD      // убрать поддержку скачивания файлов с сервера
```
</details>

<details>
<summary>Парсинг</summary>

```cpp
int argLength(имя);             // длина текста в полученном значении
int argLength();

// ================ URI =================
String uri();                   // адрес текущей страницы
bool uri(uri);                  // true если uri совпадает
bool uriSub(const String& s);   // true если uri начинается с
String uriNameSub(int idx = 1); // вернёт часть uri, находящейся под номером idx после разделителя /
bool root();                    // открыта главная страница сайта /

// =============== FORM ===============
bool form();                    // вернёт true, если было нажатие на любой submit
bool form(имя);                 // вернёт true, если был submit с указанной формы
bool formSub(имя);              // вернёт true, если имя формы НАЧИНАЕТСЯ с указанного
String formName();              // получить имя текущей submit формы
String formNameSub(int idx);    // вернёт часть имени формы, находящейся под номером idx после разделителя /

// ============== REQUEST =============
bool request();         // вернёт true, если был http запрос
bool request(url);      // вернёт true, если был http запрос на указанный url

// =============== CLICK ==============
bool click();                   // вернёт true, если был клик по (кнопка, чекбокс, свитч, слайдер, селектор)
bool click(имя);                // вернёт true, если был клик по указанному элементу
String clickName();             // получить имя текущего кликнутого компонента
bool clickSub(имя);             // вернёт true, если имя кликнутого компонента НАЧИНАЕТСЯ с указанного
String clickNameSub(int idx);   // вернёт часть имени кликнутого компонента, находящейся под номером idx после разделителя /

bool clickDown(имя);            // вернёт true, если кнопка была нажата
bool clickDownSub(имя);         // имя компонента НАЧИНАЕТСЯ с указанного
bool clickUp(имя);              // вернёт true, если кнопка была отпущена
bool clickUpSub(имя);           // имя компонента НАЧИНАЕТСЯ с указанного

// =============== UPDATE ==============
bool update();                  // вернёт true, если было обновление
bool update(имя);               // вернёт true, если было update с указанного компонента
bool updateSub(имя);            // вернёт true, если имя обновляемого компонента НАЧИНАЕТСЯ с указанного
String updateName();            // вернёт имя обновлённого компонента
String updateNameSub(int idx);  // вернёт часть имени обновляемого компонента, находящейся под номером idx после разделителя /

// автоматическое обновление. Отправит значение из указанной переменной
// Вернёт true в момент обновления
bool updateString(имя, String& f);
bool updateInt(имя, int f);
bool updateFloat(имя, float f, int dec = 2);
bool updateBool(имя, bool f);
bool updateDate(имя, GPdate f);
bool updateTime(имя, GPtime f);
bool updateColor(имя, GPcolor f);

bool updateLog(const String& n, GPlog& log);

// =============== ANSWER ==============
void answer(const String& s;    // отправить ответ на обновление
void answer(GPcolor col);       // ответ с цветом
void answer(GPdate date);       // ответ с датой
void answer(GPtime time);       // ответ со временем
void answer(int v);             // ответ с числом
void answer(float v, uint8_t dec);          // ответ с float и кол-вом знаков
void answer(int16_t* v, int am);            // массив int размерностью am, для графика
void answer(int16_t* v, int am, int dec);   // + делитель

// ========= ПОЛУЧЕНИЕ ЗНАЧЕНИЙ ==========
// ОПАСНЫЕ ФУНКЦИИ (не проверяют есть ли запрос). Конвертируют и возвращают значение
String getString(имя);          // получить String строку с компонента
int getInt(имя);                // получить число с компонента
float getFloat(имя);            // получить float с компонента
bool getBool(имя);              // получить состояние чекбокса/свитча
GPdate getDate(имя);            // получить дату с компонента
GPtime getTime(имя);            // получить время с компонента
GPcolor getColor(имя);          // получить цвет с компонента

// вариант без имени (нулевой аргумент), опрашивать только в условии, например if (p.click("name")) Serial.println(p.getString())
String getString();             // получить String строку с компонента
int getInt();                   // получить число с компонента
float getFloat();               // получить float с компонента
bool getBool();                 // получить состояние чекбокса/свитча
GPdate getDate();               // получить дату с компонента
GPtime getTime();               // получить время с компонента
GPcolor getColor();             // получить цвет с компонента

// БЕЗОПАСНЫЕ ФУНКЦИИ (проверяют запрос). Копируют данные из запроса в переменную
// вернёт true, если имя компонента есть в запросе. Можно использовать для form() и click()
bool copyStr(имя, char* t);           // переписать в char массив
bool copyStr(имя, char* t, int len);  // + размер массива
bool copyString(имя, String& t);
bool copyInt(имя, int& t);
bool copyFloat(имя, float& t);
bool copyBool(имя, bool& t);
bool copyDate(имя, GPdate& t);
bool copyTime(имя, GPtime& t);
bool copyColor(имя, GPcolor& t);

// для автоматического опроса click
bool clickStr(имя, char* t);           // переписать в char массив
bool clickStr(имя, char* t, int len);  // + размер массива
bool clickString(имя, String& t);
bool clickInt(имя, int& t);
bool clickFloat(имя, float& t);
bool clickBool(имя, bool& t);
bool clickDate(имя, GPdate& t);
bool clickTime(имя, GPtime& t);
bool clickColor(имя, GPcolor& t);
```
</details>

## Прочие инструменты
<details>
<summary>Хранение и изменение даты GPdate</summary>

```cpp
// структура для хранения даты GPdate
// переменные
uint16_t year;
uint8_t month, day;

// инициализация
GPdate();
GPdate(int year, int month, int day);   // из трёх чисел
GPdate(String str);                     // из строки вида yyyy-mm-dd

// методы
void set(int nyear, int nmonth, int nday);     // установить
String encode();            // преобразовать в строку вида yyyy-mm-dd
void decode(String str);    // обновить из строки вида yyyy-mm-dd
```
</details>

<details>
<summary>Хранение и изменение времени GPtime</summary>

```cpp
// структура для хранения времени GPtime
// переменные
uint8_t hour, minute, second;

// инициализация
GPtime();
GPtime(int hour, int minute, int second);   // из трёх чисел
GPtime(String str);                         // из строки вида hh:mm:ss

// методы
void set(int nhour, int nminute, int nsecond = 0);  // установить
String encode();            // преобразовать в строку вида hh:mm:ss
void decode(String str);    // обновить из строки вида hh:mm:ss
```
</details>

<details>
<summary>Хранение и изменение времени GPunix</summary>

```cpp
// получить unix время для графика
uint32_t GPunix(год, месяц, день, час, минута, секунда);
uint32_t GPunix(год, месяц, день, час, минута, секунда, gmt);
uint32_t GPunix(GPdate d, GPtime t);
uint32_t GPunix(GPdate d, GPtime t, int8_t gmt);
// gmt - часовой пояс, по умолч. 0 (пример: Москва gmt = 3)
// месяц и день начинаются с 1, не с 0!
```
</details>

<details>
<summary>Хранение и изменение цвета GPcolor</summary>

```cpp
// см. пример gpcolor_demo

// структура для хранения цвета GPcolor
// переменные
uint8_t r, g, b;

// инициализация
GPcolor();
GPcolor(uint32_t color);
GPcolor(byte r, byte g, byte b);
GPcolor(String s)           // из строки вида #RRGGBB

// методы
String encode();            // преобразовать в строку вида #RRGGBB
void decode(String str);    // обновить из строки вида #RRGGBB
void setRGB(r, g, b);       // установить цвет побайтно
void setHEX(uint32_t col);  // установить 24 бит цвет
uint32_t getHEX();          // получить 24 бит цвет

// к структуре можно присвоить uint32_t число
```
</details>

<details>
<summary>Утилиты</summary>

```cpp
// получить номер, под которым name входит в list вида "val1,val2,val3"
int GPinList(const String& s, const String& list);

// получить строку, которая входит в список list "val1,val2,val3" под номером idx
String GPlistIdx(int idx, const String& li);

// + указать свой разделитель
String GPlistIdx(int idx, const String& li, char div);

// получить тип файла (вида image/png) по его пути uri
String GPfileType(const String& uri);

// добавить новое значение в массив с перемоткой (для графиков)
GPaddInt(int16_t val, int16_t* arr, uint8_t am);        // новое значение, массив, размер массива
GPaddUnix(uint32_t val, uint32_t* arr, uint8_t am);     // новое значение, массив, размер массива
GPaddUnixS(int16_t val, uint32_t* arr, uint8_t am);     // добавить секунды, массив, размер массива

PGM_P GPgetAlign(GPalign a);    // получить align для flex

```
</details>

<details>
<summary>OTA update</summary>
В объекте класса GyverPortal живёт объект OTA класса CustomOTAUpdate. К нему можно применить:

```cpp
void attachUpdateBuild(void (*handler)(bool UpdateEnd, const String& UpdateError);   // подключить функцию-билдер страницы OTA update
void detachUpdateBuild();     // отключить функцию-билдер страницы OTA update
void attachBeforeRestart(void (*handler)());     // подключить функцию, которая вызывается перед рестартом платы
void detachBeforeRestart();     // подключить функцию, которая вызывается перед рестартом платы
void attachAbort(void (*handler)());   // подключить функцию, которая вызывается при прерывании загрузки обновления
void detachAbort();      // подключить функцию, которая вызывается при прерывании загрузки обновления
```
</details>

## Таблица поддержки режимов работы компонентами

| Компонент | form() | click() | update() | Парсинг (getX, copyX, clickX) |
| ------------ |:------:|:-------:|:--------:|:---|
| TITLE        |        |         |    ✔    |  |
| LABEL        |        |         |    ✔    |  |
| LABEL_BLOCK  |        |         |    ✔    |  |
| SPAN         |        |         |    ✔    |  |
| BUTTON       |        |   ✔     |         |  |
| BUTTON_MINI  |        |   ✔     |         |  |
| NUMBER       |   ✔   |   ✔     |    ✔    | Int  |
| NUMBER_F     |   ✔   |   ✔     |    ✔    | Float  |
| TEXT         |   ✔   |   ✔     |    ✔    | Str, String  |
| PASS         |   ✔   |   ✔     |    ✔    | Str, String  |
| AREA         |   ✔   |   ✔     |    ✔    | Str, String  |
| CHECK        |   ✔   |   ✔     |    ✔    | Bool  |
| SWITCH       |   ✔   |   ✔     |    ✔    | Bool  |
| DATE         |   ✔   |   ✔     |    ✔    | Date  |
| TIME         |   ✔   |   ✔     |    ✔    | Time  |
| COLOR        |   ✔   |   ✔     |    ✔    | Color  |
| SLIDER       |   ✔   |   ✔     |    ✔    | Int, Float  |
| SPINNER      |   ✔   |   ✔     |    ✔    | Int, Float  |
| SELECT       |   ✔   |   ✔     |    ✔    | Int  |
| LED_RED      |   ✔   |          |    ✔    |  |
| LED_GREEN    |   ✔   |          |    ✔    |  |
| LED          |   ✔   |          |    ✔    |  |