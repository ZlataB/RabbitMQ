# Домашнее задание к занятию "`Очереди RabbitMQ`" - `Брусенцева Злата`


---

### Задание 1 - Установка RabbitMQ

На виртуальную машину `rmq01` установлен брокер сообщений `rabbitmq-server`, активирован плагин веб-интерфейса `rabbitmq_management`, выполнен вход в панель управления по порту `15672`.

![Веб-интерфейс RabbitMQ](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-05.jpg)

---

### Задание 2 - Отправка и получение сообщений

Установлен Python 3 и библиотека `pika`. В скриптах `producer.py` и `consumer.py` адрес подключения изменён на IP-адрес сервера (`192.168.88.5`).

1) **Очередь `hello` с отправленным сообщением в веб-интерфейсе после запуска `producer.py`:**
![Очередь hello в веб-интерфейсе](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-09.jpg)
3) **Результат получения сообщения после запуска `consumer.py`:**
![Получение сообщения consumer.py](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-13.jpg)
---

### Задание 3 - Подготовка HA кластера

Развёрнута вторая виртуальная машина `rmq02`, имена и IP-адреса обеих нод (`rmq01` и `rmq02`) прописаны в `/etc/hosts`. Синхронизирован файл `.erlang.cookie`, ноды объединены в единый кластер, настроена политика зеркалирования очередей `ha-all`.

1) **Доступные ноды в кластере (`Overview -> Nodes`):**
![Ноды кластера в веб-интерфейсе](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-16.jpg)
3) **Включённая политика отказоустойчивости `ha-all` (`Admin -> Policies`):**
![Политика ha-all в веб-интерфейсе](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-19.jpg)
4) **Статус кластера (`rabbitmqctl cluster_status`) на обеих нодах:**
* Нода `rmq01`:
![Статус кластера на rmq01](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-25.jpg)
* Нода `rmq02`:
![Статус кластера на rmq02](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-28.jpg)
4) **Проверка репликации сообщений (`rabbitmqadmin get queue='hello'`) на каждой ноде после запуска `producer.py`:**
* Нода `rmq01`:
![Проверка очереди на rmq01](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-31.jpg)
* Нода `rmq02`:
![Проверка очереди на rmq02](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-34.jpg)
5) **Проверка отказоустойчивости (остановка `rmq01` и чтение сообщения через `consumer.py` со второй ноды `rmq02`):**
![Работа consumer.py после отключения первой ноды](https://github.com/ZlataB/RabbitMQ/blob/main/photo_2026-12-20_16-02-38.jpg)
