1. Получить API ключ, отправив письмо по адресу support@mobmaps.yandex.ru с темой "Yandex.Mobmaps"
1. Скачать архив библиотеки из [секции "Downloads"](https://github.com/yandexmobile/yandexmapkit-ios/downloads)
1. Распаковать и добавить в проект папку ``YandexMapKit``
1. Добавить в проект следующие фреймворки и библиотеки:
    * ``AVFoundation``
    * ``CoreData``
    * ``CoreLocation``
    * ``CoreTelephony``
    * ``QuartzCore``
    * ``MessageUI``
    * ``OpenGLES``
    * ``Security``
    * ``SystemConfiguration``
    * ``libsqlite3.dylib``
    * ``libstdc++``
    * ``libxml2.dylib``
    * ``libYandexMapKit``
    * ``libz.dylib``
1. Если важна совместимость с iOS 3.x, то к списку фреймворков и библиотек из предыдущего шага нужно добавить ``UIKit.framework``. Затем для ``MessageUI`` и ``UIKit`` необходимо выставить тип линковки в ``Optional``.
1. Добавить следующий флаг линковки: -all_load
