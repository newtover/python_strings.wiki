## Введение

Сегодня я хочу поговорить про строковые типы данных в питоне. С одной стороны кажется, что тут и говорить особо не о чем: все и так всё понимают и про юникод, и про кодировки; с другой - я довольно часто сталкиваюсь с разработчиками, у которых это понимание живет где-то в изоляции от кода, который они пишут, а периодически возникающие ошибки UnicodeDecodeError, особенно во второй версии питона, вызывают у них злобу и ощущение, что в питоне никак не могут починить какой-то назойливый баг, но им сейчас не до того, чтобы потратить свое время и сформулировать описание этого бага. Тем более баг довольно частый - наверняка, уже кто-то написал, а там всё починить не могут.

Поскольку в третьем питоне эти ошибки проявляются гораздо реже, часто можно услышать, что в третьем питоне "наконец-то починили юникод: ну вот декоды, энкоды и вот это всё. Не помню точно, что там для чего". Я считаю, что это не очень хорошо, поэтому основная цель моего рассказа - внести некоторую ясность касательно природы ошибок UnicodeDecodeError, ну и попутно обратить внимание на некоторые, возможно, неочевидные места.

Стоит отметить, что никакой эзотерической мудрости я тут не открою, а большая часть того, что я собираюсь рассказать изложена в разделе [Unicode HOWTO](https://docs.python.org/3/howto/unicode.html) документации по питону. Имеет смысл не полениться и прочитать этот документ и для второй, и для третьей версии питона - изменений там немного и они сразу бросаются в глаза. На этом вступление можно закончить и перейти к сути.

## Строковые типы и немного истории

Суть заключается в том, что пишем, читаем и считаем мы символы, а компьютер оперирует байтами. Чтобы не путаться, нам нужно два разных типа данных: один про символы, а другой - про байты. 

К сожалению, на практике это не всегда так. Еще совсем недавно в мире программирования необходимости держать два отдельных типа не было: в конце 60-х (1968) стандартизировали ASCII - стандарт, который отображал множество символов латинского алфавита, арабские цифры, пунктуацию и еще несколько полезных символов в числа от нуля до 127 и на кодирование которого требуется 7 бит. При этом при программировании удобно оперировать блоками размером в степень двойки, а структуры выравнивать относительно этих блоков. Так функции для работы с файлами на низком уровне оперируют байтами, указывая целое их количество, которые они хотят прочитать или записать. Лишний бит в байте позволял придумать, что бы еще такое выразить дополнительными 128 ячейками, куда с запасом ложились, например, все символы кириллицы и всякие значки для рисования таблиц на экране. Необходимости смешивать между собой несколько алфавитов для большинства задач особо не было, а все программисты понимали, что если в строке какие-то произвольные бинарные данные, то их просто не надо печатать и пытаться осмыслить как текст, зато есть универсальные функции для работы с такими байтовыми строками.

Потом необходимость в смешении алфавитов возникла, и в 80-х придумали Юникод (стандарт, который отображает разные символы во множество чисел от 0 до ~ 65,5 тысяч), но массовой потребности в нем до конца девяностых особо не было, а некоторые из ныне популярных языков программирования зародились чуть раньше этого момента и вошли в двухтысячные с одним типом данных, которым выражают и байты, и символы, а в довесок дополнительным типом, который как-то выражает идею только символьного типа, но заодно повторяет интерфейс однобайтовой строки (чтобы долго не переучиваться).

В случае питона таким типом стал unicode, описанный в PEP 100 и появившийся в версии 2.0. Со второго питона мы и начнем.

Ниже мы видим типичное приглашение питона на убунте. Питон тут правда не из пакетов убунты, а из миникоды:

```
Python 2.7.14 |Anaconda, Inc.| (default, Nov  8 2017, 22:44:41)
[GCC 7.2.0] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> s1 = 'жаба'
>>> s2 = u'жаба'
>>> s1
'\xd0\xb6\xd0\xb0\xd0\xb1\xd0\xb0!1'
>>> s2
u'\u0436\u0430\u0431\u0430!1'
>>>
```
Что мы можем сказать про содержимое переменных s1 и s2? Мы видим, что в переменной s1 типа str лежат какие-то байты. В общем случае мы не можем ничего сказать, что именно они обозначают. В переменной же s2 типа unicode у нас лежит какой-то текст из шести значков, причем теперь мы можем сказать, что они обозначают:
```
>>> import unicodedata as ud
>>> for ch in s2: print 'U+{:04o} {} {}'.format(ord(ch), ud.category(ch), ud.name(ch))
...
U+2066 Ll CYRILLIC SMALL LETTER ZHE
U+2060 Ll CYRILLIC SMALL LETTER A
U+2061 Ll CYRILLIC SMALL LETTER BE
U+2060 Ll CYRILLIC SMALL LETTER A
U+0041 Po EXCLAMATION MARK
U+0061 Nd DIGIT ONE 
```
Еще раз: в переменной s1 лежат какие-то байты, то есть последовательность значений от 0-255, которые по счастливой случайности могут сложиться в какой-то текст на нашем мониторе, если их отправить на печать, но гарантий этого нет.
А в переменной s2 лежит текст как последовательность кодов символов (code points) из стандарта Unicode.

Конкретный способ представить последовательность символов байтами называют кодировкой. По-английски это будет encoding, char set или char page. То есть, для того, чтобы получить из текста байты, мы кодируем текст какой-то кодировкой (encode), а чтобы получить текст из байтов, байты нам нужно декодировать (decode) какой-то кодировкой.
```
>>> u'abc'.encode('utf-8')  # encode text into bytes with an encoding
'abc'
>>> 'abc'.decode('cp1251')   # decode text from bytes
u'abc'
```
Символы ascii при этом, чаще всего остаются на своих местах и в str, и в unicode, но могут и не остаться:
```
>>> s = r'C:\Users\newtover\test.txt~'  # string of bytes
>>> max(ord(ch) for ch in s)            # check whether all are ascii, i.e. <= 127
126
>>> print s.decode('shift_jisx0213').encode('utf-8')
C:¥Users¥newtover¥test.txt‾
```
## Стандартный ввод

Вернемся к нашим переменным s1 и s2 и обратим внимание, что, во-первых, питон как-то справился с тем, чтобы байты внутри литерала unicode декодировать в нужный нам текст, а во-вторых, длина строк отличается.
```
>>> len(s1)
10
>>> len(s2)
6
```
Почему так? Потому что, видимо, наш питон как-то знает, что из стандартного ввода к нам приходят символы в многобайтовой кодировке. Проверим:
```
>>> import sys
>>> print sys.stdin.encoding
UTF-8
>>> s1.decode(sys.stdin.encoding) == s2
True
>>> s2.encode(sys.stdin.encoding) == s1
True
```
Заподозрим, что он это как-то знает из настроек локали и попробуем его обмануть:
```
(py27) vagrant@vagrant:~$ sudo locale-gen ru_RU.KOI8-R
Generating locales (this might take a while)...
  ru_RU.KOI8-R... done
Generation complete.
(py27) vagrant@vagrant:~$ LC_CTYPE=ru_RU.KOI8-R python
Python 2.7.14 |Anaconda, Inc.| (default, Nov  8 2017, 22:44:41)
[GCC 7.2.0] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys; sys.stdin.encoding
'KOI8-R'
>>> 'жаба'
'\xd0\xb6\xd0\xb0\xd1\x8e\xd0\xb1\xd0\xb0\xd1'
>>> u'жаба'
u'\u043f\u2564\u043f\u255f\u043f\u2560\u043f\u255f'
>>> s2 = _; import unicodedata as ud
>>> for ch in s2[:4]: print 'U+{:04o} {} {}'.format(ord(ch), ud.category(ch), ud.name(ch))
...
U+2077 Ll CYRILLIC SMALL LETTER PE
U+22544 So BOX DRAWINGS DOWN SINGLE AND HORIZONTAL DOUBLE
U+2077 Ll CYRILLIC SMALL LETTER PE
U+22537 So BOX DRAWINGS VERTICAL DOUBLE AND RIGHT SINGLE
```
Обманули успешно: питон не справился с тем, чтобы правильно декодировать литерал юникода и там лежит какой-то мусор. Всё это потому, что есть еще кодировка терминала, который всё еще в кодировке utf-8 и по своему интерепретирует последовательности байтов при вводе и выводе. То есть это не совсем мусор: просто каждый кириллический символ, попадая в наш терминал кодируется в два байта, питон интерпретирует эти байты как символы однобайтной кодировки koi8-r, поэтому для него это выглядит как если бы мы в utf-8 написали в терминале следующее. Наши вкусы могут быть специфичны.
```
>>> 'п╤п╟п╠п╟'
'\xd0\xb6\xd0\xb0\xd1\x8e\xd0\xb1\xd0\xb0\xd1'
>>> u'п╤п╟п╠п╟'
u'\u043f\u2564\u043f\u255f\u043f\u2560\u043f\u255f'
```

Честно сказать, я не знаю, можно ли как-то программно узнать текущую кодировку термилала в линуксе, но если у нас стоят x11-utils, то мы можем эмулировать терминал в другой кодировке при помощи команды luit:
```
(py27) vagrant@vagrant:~$ LC_CTYPE=ru_RU.KOI8-R luit python
Python 2.7.14 |Anaconda, Inc.| (default, Nov  8 2017, 22:44:41)
[GCC 7.2.0] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys; sys.stdin.encoding
'KOI8-R'
>>> 'жаба'
'\xd6\xc1\xc2\xc1'
>>> u'жаба'
u'\u0436\u0430\u0431\u0430'
```
Как видим, литерал unicode снова содержит то, что нам надо, зато литерал байтовой строки теперь длиной в четыре байта.

Главная мораль, которую имеет смысл вынести из этого примера, что при написании программы мы должны четко представлять себе, что мы мыслим и работаем с текстом, а входит и выходит этот текст в нашу программу и в её исходный код в виде последовательности байтов в какой-то кодировке.

---

Пока мы не перешли к следующей теме, хочу продемонстрировать еще один интересный случай. Вернемся назад к терминалу в utf-8:
```
>>> import re
>>> re.search('м', 'жаба')     # ничего не нашли, хорошо
>>> re.search('м|н', 'жаба')   # тоже ничего не нашли, хорошо
>>> re.search('[мн]', 'жаба')  # упс, чего это вдруг?
<_sre.SRE_Match object at 0x7f04f2d46308>
>>> re.findall('[мн]', 'жаба')
['\xd0', '\xd0', '\xd0', '\xd0']
```
То есть пока мы ищем букву как последовательность байт в другой последовательности байт всё работает ожидаемо, а когда мы помещаем букву как последовательность байт во множество, эта последовательность распадается на отдельные байты, один из которых входит почти во все кириллические символы. 
 
## Откуда берется UnicodeDecodeError

Следующее, о чём я хочу поговорить, - это откуда берётся UnicodeDecodeError. Если коротко, то берутся они от попытки привести байтовую строку к типу unicode без указания кодировки:
```
>>> unicode('жаба')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd0 in position 0: ordinal not in range(128)
>>> 'жаба'.decode()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd0 in position 0: ordinal not in range(128)
```
То есть в данном случае мы не указываем никакую кодировку или же передаем вместо кодировки None. В этом случае, как мы видим, питон пытается декодировать байты кодировкой ascii и, встретив значение выше 127 - ругается. Кто и зачем это делает? Делает это чаще всего автоматическое приведение типов:
```
>>> u'Mickey' + ' Mouse'
u'Mickey Mouse'
>>> u'Mickey Mouse' + ' - мышь'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd0 in position 3: ordinal not in range(128)
```
Причем такое приведение случается не только в случае конкатенации, а во всех строковых функциях, когда мы смешиваем типы str и unicode:
```
>>> u'жаба'.index('ж')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd0 in position 0: ordinal not in range(128)
>>> 'жаба'.index(u'ж')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd0 in position 0: ordinal not in range(128)
>>> 'жаба'.split(u'')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd0 in position 0: ordinal not in range(128)
```
Из этого следует простое правило: как только вы получили откуда-то снаружи строку байт и собираетесь с ней поработать как с текстом - убедитесь, что вы привели её к типу unicode самостоятельно. Тут правда сразу возникает опасение, что что-то может пойти не так, если мы читаем откуда-то ввод чанками и граница чанков прошла посередине многобайтового символа:
```
>>> s1 = 'жаба'
>>> s1
'\xd0\xb6\xd0\xb0\xd0\xb1\xd0\xb0'
>>> s1[:3]
'\xd0\xb6\xd0'
>>> s1[:3].decode('utf-8')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/vagrant/miniconda3/envs/py27/lib/python2.7/encodings/utf_8.py", line 16, in decode
    return codecs.utf_8_decode(input, errors, True)
UnicodeDecodeError: 'utf8' codec can't decode byte 0xd0 in position 2: unexpected end of data
```
Избежать этого можно несколькими способами, но основной - это модуль codecs:
```
>>> import codecs
>>> with codecs.open('test.txt', encoding='utf-8') as f1:
...   for line in f1:
...     print repr(line), line,
...
u'\u0436\u0430\u0431\u0430\n' жаба
u'\u0446\u0430\u043f\n' цап
```
И это рекомендуемый способ чтения текстовых файлов, где могут встретиться символы, отличные от ascii. Для чтения открытого файла, например, stdin, можно использовать codecs.EncodedFile или codecs.iterdecode. 

---

Другой распространенный способ увидеть ошибку декодирования (правда в виде SyntaxError) - это забыть указать кодировку файла с программой на питоне, если в тексте программы есть символы за границами ascii.
```
(py27) vagrant@vagrant:~$ echo print u"жаба" | python
  File "<stdin>", line 1
SyntaxError: Non-ASCII character '\xd0' in file <stdin> on line 1, but no encoding declared; see http://python.org/dev/peps/pep-0263/ for details
(py27) vagrant@vagrant:~$
(py27) vagrant@vagrant:~$ echo $'#coding: utf-8\nprint u"жаба"' | python
жаба
```
Кодировка указывается в формате комментария в первой строке программы (или во второй, если есть shebang):
```
#coding: utf-8
s1 = 'жаба'
s2 = u'жаба'
assert len(s1) == 8
```
Как и в случае стандартного ввода, длина литералов байтовых строк зависит от кодировки, в которой у нас пишется файл.

## Откуда берется UnicodeEncodeError

Ошибка UnicodeEncodeError встречается реже. Основная её причина, как и в случае декодирования, - приведение типа unicode к типу str без указания кодировки:
```
>>> str(u'жаба')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeEncodeError: 'ascii' codec can't encode characters in position 0-3: ordinal not in range(128)
>>>
>>> u'жаба'.encode()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeEncodeError: 'ascii' codec can't encode characters in position 0-3: ordinal not in range(128)
```
Относительно свежее с точки зрения второго питона место, где может встречаться приведение к типу str - это строки форматирования:
```
>>> print '%s-%s' % (u'жа', u'ба')       # интерполяция всё стерпит
жа-ба
>>> print u'{}-{}'.format(u'жа', u'ба')  # аргументы приводятся к unicode
жа-ба
>>> print '{}-{}'.format(u'жа', u'ба')   # аргументы приводятся к str
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
UnicodeEncodeError: 'ascii' codec can't encode characters in position 0-1: ordinal not in range(128)
```
Другая распространённая причина - это кодирование при записи в файл. Если в print мы передаем объект типа unicode, то интерпретатору нужно знать, какой кодировкой кодировать запись:
```
>>> with open('test2.txt', 'w') as f1:
...   print >> f1, u'жаба'
...
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
UnicodeEncodeError: 'ascii' codec can't encode characters in position 0-3: ordinal not in range(128)
```
Для решения этой проблемы опять же рекомендуется использовать модуль codecs:
```
>>> import codecs
>>> with codecs.open('test2.txt', 'w', encoding='utf-8') as f1:
...   print >> f1, u'жаба'
...
>>>
```
Более тонкий случай предыдущей проблемы - это кодирование стандартного вывода. Дело в том, что при печати командой print без указания файла мы можем не указывать кодировку. 
```
>>> import sys
>>> sys.stdout.encoding
'UTF-8'
>>> print u'жаба'
жаба
```
Эта кодировка берется из поля encoding стандартного вывода, которая, как и в случае стандартного ввода, в юникс-подобных системах попадает туда из локали. Но тут имеет смысл озвучить, что значение кодировки в эти поля может и не передаваться.
Посмотрим на примеры и поймем, почему так:
```
(py27) vagrant@vagrant:~$ python -c 'import sys; print (sys.stdin.encoding, sys.stdout.encoding)'
('UTF-8', 'UTF-8')
(py27) vagrant@vagrant:~$ echo test | python -c 'import sys; print (sys.stdin.encoding, sys.stdout.encoding)'
(None, 'UTF-8')
(py27) vagrant@vagrant:~$ python -c 'import sys; print (sys.stdin.encoding, sys.stdout.encoding)' | cat
('UTF-8', None)
(py27) vagrant@vagrant:~$ echo test | python -c 'import sys; print (sys.stdin.encoding, sys.stdout.encoding)' | cat
(None, None)
```
То есть значения этих полей определены, если ввод и вывод идут в консоль. Если же ввод или вывод мы перенаправляем, то питон не пытается делать никаких предположений о требуемой кодировке и сообщает нам об этом:
```
(py27) vagrant@vagrant:~$ python -c 'print u"\N{CYRILLIC SMALL LETTER ZHE}"' | cat
Traceback (most recent call last):
  File "<string>", line 1, in <module>
UnicodeEncodeError: 'ascii' codec can't encode character u'\u0436' in position 0: ordinal not in range(128)
```
Тем не менее, у нас есть способ подсказать питону нужную кодировку:
```
(py27) vagrant@vagrant:~$ echo test | PYTHONIOENCODING=utf-8 python -c 'import sys; print sys.stdin.encoding'
utf-8
(py27) vagrant@vagrant:~$ PYTHONIOENCODING=utf-8 python -c 'import sys; print sys.stdout.encoding' | cat
utf-8
```

## Откуда берется ascii?

Самое время немного отдохнуть и поинтересоваться, откуда берется вот это ascii и можно ли его чем-то заменить?
```
>>> import sys
>>> sys.getdefaultencoding()
'ascii'
>>> getattr(sys, 'setdefaultencoding', 'no luck')
'no luck'
```
Кажется, что функции такой нет, но она есть, правда воспользоваться ей можно только во время выполнения модуля site. Кроме того, можно, но не нужно, потому что, во-первых, с достаточной вероятностью это может поломать какие-то сторонние пакеты, которыми мы пользуемся, а, во-вторых, нет никаких гарантий, что на вход в нашу программу идут данные в кодировке utf-8, хотя часто это было бы удобно.

---

В общем случае числовое значение ячеек не задает осмысленного отношения порядка:
```
>>> s3 = u'аеёя'
>>> for ch in s3: print '{: 4n} {}'.format(ord(ch), ud.name(ch))
...
 1072 CYRILLIC SMALL LETTER A
 1077 CYRILLIC SMALL LETTER IE
 1105 CYRILLIC SMALL LETTER IO
 1103 CYRILLIC SMALL LETTER YA
>>> for ch in s3: print '{: 4n} {}'.format(ord(ch.upper()), ud.name(ch.upper()))
...
 1040 CYRILLIC CAPITAL LETTER A
 1045 CYRILLIC CAPITAL LETTER IE
 1025 CYRILLIC CAPITAL LETTER IO
 1071 CYRILLIC CAPITAL LETTER YA
```
---

* про что хочется поговорить:
  * типы str, unicode в питоне 2.7, типы str и bytes в питоне 3+, приведение из одного типа в другой
  * интерфейс типов в питоне 2.7 и питоне 3, семантика кодирования
  * кодировка текстовых файлов, в частности кодировка текста программы (литералы в файле)
  * кодировка по умолчанию при открытии текстовых файлов в разных питонах
  * кодировка стандартного ввода и вывода
  * кодировка аргументов командной строки
  * кодировка переменных окружения
  * кодировка имен файлов (чтение системными функциями, перенаправление ввода)
* опционально
  * регулярные выражения на байтах и на строке
  * использование при логировании
  * использование в тексте эксепшена

