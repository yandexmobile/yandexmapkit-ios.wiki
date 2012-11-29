1. Получить API ключ, отправив письмо по адресу mapkit@mobile.yandex.ru с темой "Получение ключа для MapKit"
1. Скачать архив библиотеки из [секции "Downloads"](https://github.com/yandexmobile/yandexmapkit-ios/downloads)
1. Распаковать и добавить в проект папку ``YandexMapKit``
1. Добавить в проект следующие фреймворки и библиотеки:
    * ``AVFoundation``
    * ``CoreData``
    * ``CoreLocation``
    * ``CoreTelephony``
    * ``libsqlite3.dylib``
    * ``libstdc++``
    * ``libxml2.dylib``
    * ``libYandexMapKit``
    * ``libz.dylib``
    * ``MessageUI``
    * ``OpenGLES``
    * ``QuartzCore``
    * ``Security``
    * ``SystemConfiguration``
1. Если важна совместимость с iOS 3.x, то к списку фреймворков и библиотек из предыдущего шага нужно добавить ``UIKit.framework``. Затем для ``MessageUI`` и ``UIKit`` необходимо выставить тип линковки в ``Optional``.
1. Добавить следующий флаг линковки (Other linker flags): -all_load

Если -all_load мешает работе другим библиотекам, можно попробовать добавить опцию -force_load только для YandexMapKit. Делается это там же, где и -all_load, только после -force_load (на строчку ниже) дрэг-и-дропните libYandexMapKit.a из дерева проекта.