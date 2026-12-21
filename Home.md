# Сделай оркестр из принтера.

Программа предназначена для создания миди из мп3 и загрузки gcode в принтер или чпу с целью звукоизвлечения.
- умеет обрабатывать мп3
 - Позволяет гибко настроить параметры
  - Помогает настроить код и получить желаемое звучание по аудиозописи принтера с телефона или микрофона
   - позволяет послушать звук
    - содержит тестовое аудио и gcode

Created by Claude , enginered by KiraArtSoft
Только вы можете обеспечить безопасность своего железа . Я не несу ответственности за ваш принтер, чпу и здоровье. 
<html>
<body>
<!--StartFragment--><h1 data-lfile-copied-in="a28093f2" data-lfile-drawn-in="a28093f2" data-lfile-clip="df6d6ab8cf0ca94e6dff8789da6abbe0" data-pm-slice="0 0 []">MIDI → steppers: мануал по запуску</h1><p>Программа превращает MIDI или MP3 в gcode, который играет музыку шаговыми двигателями 3D-принтера.</p><h2>Что нужно</h2><ul><li>Python 3.11–3.14 (на Windows при установке отметьте «Add python.exe to PATH»).</li><li>Четыре файла в одной папке: <code spellcheck="false" autocorrect="off" autocapitalize="off">gui.py</code>, <code spellcheck="false" autocorrect="off" autocapitalize="off">midi2steppers.py</code>, <code spellcheck="false" autocorrect="off" autocapitalize="off">install.py</code>, <code spellcheck="false" autocorrect="off" autocapitalize="off">requirements.txt</code>.</li><li>Телефон или микрофон для записи в WAV или MP3.</li></ul><h2>Установка (один раз)</h2><p>Откройте терминал в папке с файлами.</p><p>Windows:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>py -m venv venv
venv\Scripts\activate
python install.py</code></pre><p>Linux (Ubuntu/Debian):</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>sudo apt install python3-venv python3-tk libportaudio2
python3 -m venv venv
source venv/bin/activate
python install.py</code></pre><p>На macOS команды те же, что на Linux, но без строки <code spellcheck="false" autocorrect="off" autocapitalize="off">apt</code>.</p><h2>Запуск</h2><p>Windows:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>venv\Scripts\activate
python gui.py</code></pre><p>Linux и macOS:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>source venv/bin/activate
python gui.py</code></pre><h2>1. Настройки принтера</h2><p>По умолчанию стоят параметры Wanhao Duplicator i3: steps/mm 80 80 400, прошивка <code spellcheck="false" autocorrect="off" autocapitalize="off">repetier</code>. Три числа вводятся через пробел в порядке X Y Z.</p><p><strong>Мин. и макс. позиция</strong> задают зону, в которой будет ездить принтер. Проверьте, что она безопасна для вашей машины. Настройки сохраняются в <code spellcheck="false" autocorrect="off" autocapitalize="off">printer.json</code>, когда вы сохраняете тест или gcode.</p><h2>2. Калибровка</h2><ol><li>Нажмите «Сохранить тестовый gcode…» и перенесите файл на принтер.</li><li>Уберите всё со стола.</li><li>Включите запись на телефоне <strong>до</strong> старта печати, положите телефон туда, откуда будете слушать.</li><li>Дождитесь конца: после парковки X, Y и Z по очереди играют гамму, около 51 с.</li><li>Нажмите «Загрузить запись теста (WAV/MP3)…». В окне появится средняя громкость осей.</li></ol><p>Запись нужно загружать после каждого запуска программы. Новый тест нужен, если вы передвинули принтер, поменяли поверхность под ним или настройки.</p><h2>3. Музыка</h2><p>Нажмите «Открыть MIDI или MP3…».</p><ul><li><strong>MIDI</strong> даёт лучший результат.</li><li><strong>MP3</strong> распознаётся в ноты. Хорошо получается один инструмент, песни с вокалом и ударными распознаются плохо. Если нот слишком много, поднимите порог или минимальную длину ноты и откройте файл заново.</li></ul><p>«▶ MIDI» играет ноты как есть, «▶ Как на принтере» играет то, что пойдёт в gcode. Резонансы принтера прослушивание не передаёт. «■ Стоп» останавливает звук.</p><h2>4. Gcode</h2><p>Оставьте «Транспонирование» пустым для автоматического подбора или введите число полутонов. Для Carol of the Bells значение <code spellcheck="false" autocorrect="off" autocapitalize="off">9</code> даёт почти то же, что <code spellcheck="false" autocorrect="off" autocapitalize="off">bells_v2.gcode</code>.</p><p>Нажмите «Конвертировать и сохранить…» и отправьте файл на принтер.</p><h2>Безопасность</h2><ul><li>Файл сам паркует все оси (<code spellcheck="false" autocorrect="off" autocapitalize="off">G28</code>), поэтому стол должен быть пустым.</li><li>Первый запуск нового файла держите руку у выключателя.</li><li>Если слышны удары или пропуск шагов, остановите печать и проверьте границы и скорости.</li></ul><h2>Если что-то не работает</h2>
Проблема | Что делать
-- | --
«basic-pitch not satisfied» или «Нужен basic-pitch» | Удалите папку venv, создайте заново и запустите python install.py. Не ставьте basic-pitch[onnx] напрямую
pip check жалуется на зависимости basic-pitch | Это ожидаемо: пакет ставится без них
Нет модуля tkinter | На Linux установите python3-tk
Нет звука при прослушивании | Проверьте устройство вывода по умолчанию, на Linux установите libportaudio2
«Слишком быстро для оси» | Проверьте макс. скорость или уменьшите транспонирование
Предупреждение «запись обрезана» | Перезапишите тест целиком

<h2>Без окна (командная строка)</h2><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>python midi2steppers.py config
python midi2steppers.py test
python midi2steppers.py convert song.mid --rec test.wav -o song.gcode</code></pre><p>Команда <code spellcheck="false" autocorrect="off" autocapitalize="off">config</code> создаёт <code spellcheck="false" autocorrect="off" autocapitalize="off">printer.json</code> с настройками по умолчанию. Если файл уже есть, она ничего не меняет.</p><!--EndFragment-->
</body>
</html>