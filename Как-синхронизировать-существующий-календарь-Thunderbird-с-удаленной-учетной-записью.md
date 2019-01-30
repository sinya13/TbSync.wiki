Невозможно связать существующие локальные календари напрямую с удаленной учетной записью. Вы должны скопировать их в удаленную учетную запись. Thunderbird предоставляет удобные функции экспорта / импорта для выполнения требуемой задачи копирования. После синхронизации календаря с удаленным сервером вы можете удалить или скрыть исходный локальный календарь и работать только с версией сервера в будущем.

Следующие шаги описывают, как скопировать локальный календарь "Privat" в учетную запись удаленного сервера.

 1. Настройте свой аккаунт в диспетчере аккаунтов TbSync и подпишитесь на календарь, с которым вы хотите синхронизировать свой локальный календарь Thunderbird. В этом примере «Kalender (Outlook)» используется:

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/TbSync_005.png)

    2. Export the local Thunderbird calendar "Privat" to an iCalendar file (*.ics):

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/ExportImport_001.PNG)

    3. Import that exported iCalendar file again ...

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/ExportImport_002.PNG)

... and choose the desired remote calendar as the target:

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/ExportImport_005.PNG)

After the import has finished sync the account and verify on the server (or on another client) that all events are indeed available in the remote account. If so then you can hide the original local calendar and only work with the server calendar from then on. All local changes to the TbSync calendar will by synced to the server and will be available to other clients as well.
