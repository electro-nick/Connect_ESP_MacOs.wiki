# Welcome to the Connect_ESP_MacOs wiki!

Для начала необходимо объявить и инициализировать класс **UDP** для общения с **ESP**.

Первое что необходимо это объявить переменную класса udp:

`var udp: UDP? = nil`

Далее инициализируем класс, прописываем айпи и порт, и передаем слушатель как параметр функции:

Айпи мы прописывали в arduino IDE. Он статичен.

### Инициализация:
* `udp = UDP(ip: "192.168.0.187", port: 4210, onSuccess: { stateServer in ... })`

* `onSuccess: { stateServer in ... }` - это слушатель. Когда мы отправляем данные на ESP, то она возвращает нам ответ как раз таки сюда. [Смотреть пример](https://github.com/electro-nick/Connect_ESP_MacOs/blob/master/SketchApp/ViewController.swift). 25 строка!

Внутри есть метод `DispatchQueue.main.async { }`. Он нужен для того что бы обновлять визуал внутри потока.
 
Этот класс позволяет использовать 1 метод.

### Методы:
1. `func send( key: String, value: String, onError: @escaping ( String ) -> Void)`
2. `func receive(onSuccess: @escaping ( StateServerHelper.State? ) -> Void)

### Описание:
1. Отправка строки на ESP
2. Получение модели данных из ESP.

### Примеры:

1. `udp?.send(key: "power", value: "1", onError: { err in print(err) })` - Включить лампу.
2. `udp?.send(key: "brightness", value: "60", onError: { err in print(err) })` - Установить яркость лампы. от 0 до 255.
3. `udp?.send(key: "mode", value: "2", onError: { err in print(err) })` - Установить 2 режим работы лампы.
4. `udp?.send(key: "getPowerState", value: "", onError: { err in print(err) })` - Тут уже сложнее. Более подробно описано ниже.

Данный метод необходимо вызывать в отдельном потоке.
Для начала инициализируем классс таймера.

* `Timer timer = new Timer();`
* `timer.Interval = 1000;`
* `timer.Tick += new EventHandler(TimerEventProcessor);`
* `timer.Start();`

Далее прописываем функцию, которая будет вызываться каждую 1000 миллисекунду. То есть 1 секунду.

* `private void TimerEventProcessor(object sender, EventArgs e)`

После чего в ней получаем данные из ESP.

* `ServerData serverData = udp.GetServerData();`

Более наглядно видно в коде:

![](https://github.com/electro-nick/Connect_Esp_Windows/blob/master/images/code3.png)

