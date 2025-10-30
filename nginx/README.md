1. Установил Docker

![Снимок экрана 2025-10-30 в 14.26.32.png](../../../../../var/folders/d8/ntklg08s7rn9nk_12twxvq5c0000gn/T/TemporaryItems/NSIRD_screencaptureui_broe13/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202025-10-30%20%D0%B2%2014.26.32.png)

2. Установил nginx!

![Снимок экрана 2025-10-30 в 14.25.36.png](../../../../../var/folders/d8/ntklg08s7rn9nk_12twxvq5c0000gn/T/TemporaryItems/NSIRD_screencaptureui_OJ72cx/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202025-10-30%20%D0%B2%2014.25.36.png)

3. Создал проект в PyCharm
4. Создал Docker файл и index.html
5. Забилдил с помощью команды docker build --no-cache -t nginx:latest .
6. Запустил через команду docker run -d -p 8080:80 --name my-html-container nginx:latest


![img.png](img.png)