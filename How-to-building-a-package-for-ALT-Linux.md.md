## Как собрать пакет для ALT Linux.

### Введение

Данная реализация исходного кода предусматривает установку в системе, в каталоги /usr/bin, /usr/lib, /usr/share.

Во время запуска игры движок определяет место запуска, и если запуск произошел из каталога /usr/bin, то переходит в режим поиска библиотек в системных каталогах. Также добавляет поиск игровых данных в различных каталогах. О поиске игровых данных будет написано ниже.

В противном случае движок считает, что произошел локальный запуск игры и будет искать игровые данные в корневом каталоге игры. Пользовательские данные, такие как настройки игры, журнал, сохранения, демки, будут находиться в:
<пред>
~/.local/share/Serious-Engine/serioussam/ — для TFE
~/.local/share/Serious-Engine/serioussamse/ — для TSE
</pre>

Если запустить игру с ключом **<span style="color:blue">+portable</span>**, то будет полноценный портативный режим и пользовательские данные, такие как настройки игры, лог, сохранения, демки также будут находиться в корневом каталоге игры.

#### Соглашения об именах для исполняемых файлов и библиотек

Внутреннее название игры для Serious Sam The First Encounter — **<span style="color:blue">serioussam</span>**, для Serious Sam The Second Encounter — **<span style="color:blue">serioussamse</span>**.
Эти имена изначально приняты в движке и используются, например, в сетевой игре и на мастер-сервере.

#### Расположение исполняемых файлов, библиотек и библиотек модификаций.

Исполняемые файлы игры находятся в папке «/usr/bin».
<pre>
/usr/bin/"внутреннее имя игры"
</pre>

В этом же каталоге находится выделенный сервер и утилита для создания шрифтов для игры.
<pre>
/usr/bin/"внутреннее имя игры"-ded
/usr/bin/"внутреннее имя игры"-mkfont
</pre>

Игровые библиотеки будут искать в следующих [каталогах:](https://github.com/tx00100xt/SeriousSamClassic/blob/main/SamTFE/Sources/Engine/Engine.cpp#L748)
<pre>
/usr/lib/"внутреннее имя игры"/
/usr/lib64/"внутреннее имя игры"/
/usr/lib/i386-linux-gnu/"внутреннее имя игры"/
/usr/lib/x86_64-linux-gnu/"внутреннее имя игры"/
/usr/lib/arm-linux-gnueabihf/"внутреннее имя игры"/
/usr/lib/aarch64-linux-gnu/"внутреннее имя игры"/
</pre>

Расположение библиотек модификаций тоже по такому же принципу.
<pre>
/usr/lib/"внутреннее название игры"/"имя мода"/
/usr/lib64/"внутреннее имя игры"/"имя мода"/
/usr/lib/i386-linux-gnu/"внутреннее имя игры"/"имя мода"/
/usr/lib/x86_64-linux-gnu/"внутреннее имя игры"/"имя мода"/
/usr/lib/arm-linux-gnueabihf/"внутреннее имя игры"/"Имя мода"/
/usr/lib/aarch64-linux-gnu/"внутреннее имя игры"/"имя мода"/
</pre>

Игровым библиотекам назначается суффикс, определенный в файле ModEXT.txt.
Суффикс присваивается как библиотекам игр, так и библиотекам модов.

Движок библиотеки игр должен находиться в стандартной области поиска библиотеки. В одном из:
<pre>
/usr/lib
/usr/lib64
/usr/lib/i386-linux-gnu
/usr/lib/x86_64-linux-gnu
/usr/lib/arm-linux-gnueabihf
/usr/lib/aarch64-linux-gnu
</pre>

Исполняемый файл игры сначала загружает библиотеку движка, которая загружает остальные библиотеки из подкаталога с внутренним именем игры.

Чтобы получить выходные имена по соглашению, используйте ключ сборки cmake **-DCMAKE_INSTALL_PREFIX:PATH=/usr**

В соответствии с соглашением об именах мы получаем следующее расположение исполняемых файлов, игровых библиотек Serious Sam The First Encounter и Serious Sam The Second Encounter для ALT LInux x86_64:

<pre>
/usr/bin/serioussam
/usr/bin/serioussam-ded
/usr/bin/serioussam-mkfont
/usr/lib64/libEngine.so
/usr/lib64/serioussam/libShaders.so
/usr/lib64/serioussam/libGame.so
/usr/lib64/serioussam/libEntities.so
/usr/lib64/serioussam/libamp11lib.so
/usr/bin/serioussamse
/usr/bin/serioussamse-ded
/usr/bin/serioussamse-mkfont
/usr/lib64/libEngineMP.so
/usr/lib64/serioussamse/libShaders.so
/usr/lib64/serioussamse/libGameMP.so
/usr/lib64/serioussamse/libEntitiesMP.so
/usr/lib64/serioussamse/libamp11lib.so
</pre>

Для мода XPLUS:
<pre>
/usr/lib64/serioussam/XPLUS/libGame.so
/usr/lib64/serioussam/XPLUS/libEntities.so
/usr/lib64/serioussamse/XPLUS/libGameMP.so
/usr/lib64/serioussamse/XPLUS/libEntitiesMP.so
</pre>

Для мода Serious Sam Alpha Remake (SSA):
<pre>
/usr/lib64/serioussam/SSA/libGame.so
/usr/lib64/serioussam/SSA/libEntities.so
</pre>

#### Расположение игровых данных, пользовательских данных и модификаций данных

Во время запуска игры движок определяет место запуска, и если запуск произошел из каталога /usr/bin, то данные игры будут искаться по рекомендованным путям. Если игровые данные не будут найдены по рекомендованным путям, то поиск будет в домашней директории, а при нахождении файлов игры путь будет записан в конфигурационный файл (не рекомендуется). Если файлы игры не найдены, появится окно сообщения.

Рекомендуемые пути для размещения игровых данных:
<pre>
/usr/share/serioussam/ — для TFE
/usr/share/serioussamse/ — для TSE
</pre>
или
<pre>
~/.local/share/Serious-Engine/serioussam/ — для TFE
~/.local/share/Serious-Engine/serioussamse/ — для TSE
</pre>
Данные мода:
<pre>
/usr/share/serioussam/Mods/"Имя мода" - для TFE
/usr/share/serioussamse/Mods/"Имя мода" - для TSE
</pre>
или
<pre>
~/.local/share/Serious-Engine/serioussam/Mods/"Имя мода" - для TFE
~/.local/share/Serious-Engine/serioussamse/Mods/"Имя мода" - для TSE
</pre>

Не разрешается располагать части игровых данных по разным рекомендуемым путям. Также, если вы выбрали свой собственный путь (что не рекомендуется), он должен быть единственным.

Файл SE1_10b.gro не входит в данные игры, распространяемые на компакт-дисках или в цифровых магазинах.
Если вы выбрали первый рекомендуемый вариант, установите для него значение:
<pre>
/usr/share/serioussam/SE1_10b.gro — для TFE
/usr/share/serioussamse/SE1_10b.gro — для TSE
</pre>
Если вы выбрали второй рекомендуемый вариант, то добавьте в постустановочный скрипт дополнительные строки:
```bash 
USER_NAME=$(logname)
USER_GROUP=$(id -gn $USER_NAME)
HOME_DIR=$(cat /etc/passwd | grep $USER_NAME |  sed -r 's!^[^/]+!!' | sed -r 's/:.+//')
mkdir -p $HOME_DIR/.local/share/Serious-Engine
mkdir -p $HOME_DIR/.local/share/Serious-Engine/serioussam
mkdir -p $HOME_DIR/.local/share/Serious-Engine/serioussamse
cp -rf /usr/share/serioussam/SE1_10b.gro $HOME_DIR/.local/share/Serious-Engine/serioussam
cp -rf /usr/share/serioussamse/SE1_10b.gro $HOME_DIR/.local/share/Serious-Engine/serioussamse
chown -R $USER_NAME:$USER_GROUP $HOME_DIR/.local/share/Serious-Engine
```
В качестве примера при создании пакетов и размещении данных мы выберем второй вариант рекомендуемого расположения.
* Примечание: [Вы можете скачать готовые пакеты rpm и шаблоны для сборки пакетов rpm здесь.](https://github.com/tx00100xt/serioussam-packages)

Теперь, когда мы знаем, как должны располагаться исполняемые файлы, библиотеки и игровые данные, давайте приступим к сборке пакетов rpm для Fedora/CentOS x86_64. Для работы по сборке пакетов лучше использовать отдельный компьютер или виртуальную машину.

### Установка зависимостей

