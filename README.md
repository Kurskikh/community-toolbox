# Community Toolbox

Community Toolbox помогает администраторам Kaspersky Security Center проверять состояние сервера, работать с тегами и категориями и выполнять диагностику управляемых устройств. Отдельный мастер диагностики собирает материалы для разбора проблемы и может работать на компьютере без установки Toolbox.

**[Скачать последнюю стабильную версию для Windows или Linux](https://github.com/Kurskikh/community-toolbox/releases/latest)**

В разделе **Assets** выберите файл для своей системы.

| Программа | Windows x64 | Linux x64 |
|---|---|---|
| Community Toolbox | `community-toolbox-<версия>-windows-x64.zip` | `community-toolbox-<версия>-linux-x64.zip` |
| Мастер диагностики | `diagnostic-collector-windows-x64.exe` | `diagnostic-collector-linux-x64` |

Архив Toolbox распакуйте целиком и запустите программу. В архив входят манифест с подписью, уведомления о сторонних компонентах и описание изменений. Лицензионное соглашение открывается в самой программе.

Для Linux-сборки Community Toolbox 0.3.76 требуется glibc 2.39 или новее.

Мастер диагностики запускается отдельно. В Linux после скачивания выполните `chmod +x diagnostic-collector-linux-x64`, затем `./diagnostic-collector-linux-x64`. Для сценариев, которым нужны GSI или Collect, укажите имеющийся у вас дистрибутив по запросу мастера.

[Все выпуски и описания изменений](https://github.com/Kurskikh/community-toolbox/releases)
