## Общая информация

Это база знаний с вопросами и ответами по различным тематикам, что позволяет использовать приложение в качестве самоконтроля знаний, проведения тестирования и в качестве вопросов при 
проведении собеседования. Все вопросы разбиты по топикам, которые хранятся в дереве. Пользователь может добавлять новые вопросы, топики, редактировать и удалять существующие, повышать
рейтинг вопроса. Имеется фильтр вопросов по тегам, содержимому. Можно создать экспортный список вопросов и затем распечатать его. 

Сообщения о вызове методов контроллеров записываются в файл eighty.log, расположенный в папке logs, и выводятся на консоль. Реализован сбор метрик Codahale Metrics, значения которых 
можно просмотреть с помощью jconsole, выбрав на вкладке MBeans metrics, а затем интересующую метрику и Attributes.

## Используемые технологии

При работе над приложением использованы следующие технологии: 

1. [AngularJS](https://angularjs.org/) - javascript-фреймворк от команды Google.
2. [Neo4j](http://neo4j.com/) - база данных. 
3. [Spring](http://spring.io/) - Java-фреймворк для создания REST-сервиса и доступа к базе данных.
4. [Bootstrap](http://getbootstrap.com/) - Фрейморк стилей для html-страниц.

## Установка рабочей среды

Для работы с приложением понадобятся:

* Maven 3. Используется при сборке приложения. 
* Msysgit. Используется при сборке приложения. 
* Cygwin. Используется для работы с Gitbub.
* Hubflow. Используется для работы с Gitbub.
* Firefox Portable 34.0.5. Используется для запуска интеграционных тестов.

### Установка Maven 3

1. Скачать [Maven 3](http://maven.apache.org/download.cgi) и распаковать архив в инсталляционную папку.
2. Добавить переменную среды `M2_HOME = path_to_apache_maven_directory`.
3. Добавить в переменную среды PATH `%M2_HOME%\bin`.
4. Чтобы проверить, успешно ли прошла установка, следует выполнить в командной строке команду  
`mvn -version`  
Если установка прошла успешно, будет выведено Apache Maven 3.0.4.

### Установка msysgit

Скачать файл установки [msysgit](http://msysgit.github.io/) и запустить его.

### Установка cygwin

1. Скачать файл установки [cygwin](https://cygwin.com/install.html) и запустить его.
2. На вкладке Choose a download soarce выбрать `Install from internet`, на вкладке Select Your Internet Connection - `Direct Connection`.
3. На вкладке Select Packages дополнительно выбрать `git` и `wget`.

### Установка Hubflow 

1. Запустить cygwin и скачать [HubFlow](https://github.com/datasift/gitflow), для чего выполнить команду  
`git clone https://github.com/datasift/gitflow`  
2. Перейти в созданную папку  
`cd gitflow`  
3. Из данной папки запустить cygwin с правами администратора и выполнить команду  
`./install.sh`  
В случае, если будет выведено сообщение об ошибке `Cygwin - '\r': command not found - .bashrc / .bash_profile`, выполнить следующую команду:  
`bash -x -o igncr install.sh`

### Установка Firefox Portable 34.0.5

1. Скачать файл установки [Firefox Portable 34.0.5](http://mozilla-firefox-portable.en.uptodown.com/download/92825) и запустить его.
2. После завершении установки добавить переменную среды `FF_PORTABLE = path_to_Firefox_Portable_directory/App/firefox.exe`

## Начало работы над проектом

1. После того, как рабочая среда установлена, следует скачать исходники из Github, используя команду  
`git clone https://github.com/EPAMMogilev/eighty`
2. После этого требуется перейти в папку с проектом и инициализировать локальный репозиторий  
`cd eighty`  
`git hf init`
3. Затем можно создавать фича-бранчи  
`git hf feature start [##feature_name##]`

## Сборка проекта

 Для сборки проекта имеются следующие .bat-файлы:
* dirty_build.bat - собирается development версия, unit-тесты и интеграционные тесты, проверки Code Quality с помощью findbugs, pmd, checkstyle не выполняются.
 
* commit_build.bat - собирается production версия, выполняются все тесты, jUnit и интеграционные, а также проверки Code Quality с помощью findbugs, pmd, checkstyle. 

* dirty_deploy.bat - собирается development версия, unit-тесты и интеграционные тесты, проверки Code Quality с помощью findbugs, pmd, checkstyle не выполняются. Собранный билд 
заливается на локальный сервер tomcat 7. Для того, чтобы билд можно было залить на tomcat 7, в файл *path_to_apache_tomcat\conf\tomcat-users.xml* следует добавить 
 
    ````
        <role rolename="standard"/>
        <role rolename="manager-script"/>
        <user username="tomcat-script" password="s3cret" roles="standard,manager-script"/>
    ````  
а в файл *user_home_directory\c.m2\settings.xml*:
  
    ```` 
        <server>
            <id>tomcat</id>
            <username>tomcat-script</username>
            <password>s3cret</password>
        </server>
    ````  
Перед выполнением заливки сервер должен быть запущен.
 
