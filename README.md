1. Установил Docker

2. Установил nginx!

![222.png](222.png)

3. Создал проект в PyCharm
4. Создал Docker файл и index.html
5. Забилдил с помощью команды docker build --no-cache -t nginx:latest .
6. Запустил через команду docker run -d -p 8080:80 --name my-html-container nginx:latest


![111.png](111.png)