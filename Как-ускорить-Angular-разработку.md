Данный способ позволяет значительно ускорить процесс разработки, если изменения производятся только в Angular части проекта.

1. Собираем проект как обычно и запускаем Tomcat.
2. Устанавливаем webpack и webpack-dev-server (если еще не установлены):

   _Windows:_
   ```bat
   npm -g install webpack webpack-dev-server
   ```
   _Linux и macOS:_
   ```bash
   sudo npm -g install webpack webpack-dev-server
   ```
3. Переходим в папку src/main/webapp проекта.
4. Открываем файл management.html и проверяем, что следующая строка содержит правильный адрес до портала, развернутого на Tomcat:
   ```html
   <script>var contextPath = 'http://localhost:8080/ecomm'</script>
   ```
5. Запускаем webpack-dev-server, предварительно установив переменную окружения DEVELOPMENT_MODE:

   _Windows:_
   ```bat
   set DEVELOPMENT_MODE=true
   webpack-dev-server
   ```
   _Linux и macOS:_
   ```bash
   DEVELOPMENT_MODE=true webpack-dev-server
   ```
6. Переходим по адресу http://localhost:8081 и выбираем файл management.html.
7. Теперь при любом изменении файлов, используемых Angular, будет происходить автоматическая компиляция исключительно измененных файлов, а страница будет автоматически перезагружаться. При этом, данные страница будет получать от проекта, развернутого на Tomcat.