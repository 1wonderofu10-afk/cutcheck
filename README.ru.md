# CutCheck

[Открыть CutCheck в браузере](https://1wonderofu10-afk.github.io/cutcheck/) · Перетащите SRT до 5 МБ или вставьте текст. В настройках можно изменить пороги проверки. В отчёте TXT есть текст субтитров, поэтому не публикуйте его без разрешения.

Offline SRT quality checks for video editors. Open index.html in your browser and choose a UTF-8 SRT file. No dependencies or network requests. Russian interface.

## Как проверить субтитры

1. Скачай проект через Code → Download ZIP и распакуй архив.
2. Открой index.html и выбери example.srt. У второй реплики две проблемы — пересечение и высокая скорость чтения.
3. В копии примера замени второй интервал на `00:00:02,000 --> 00:00:04,000`. Сохрани и выбери её снова. Замечаний должно остаться ноль.
4. Проверь собственный SRT. Исправляй замечания в редакторе. Исходный файл остаётся без изменений.

Пороги в 32 символа на строку, две строки и 17 символов в секунду служат подсказками. Программа ожидает блоки с пустой строкой между ними и таймкоды HH:MM:SS,mmm. При нарушении порядка реплик сначала исправь порядок и повтори проверку. Позиционирование и сложная разметка не поддерживаются.

## Development

Run `node test.cjs` with Node.js 18+ to test parsing. To report an issue, include a minimal synthetic example, expected result and browser version. Keep client files private.

MIT license.

## Обратная связь

Контакт проекта — [@1wonderofu10-afk](https://github.com/1wonderofu10-afk). На вкладке Issues нажмите New issue. Укажите браузер, ожидаемый и фактический результат. Приложите выдуманный пример вместо клиентских субтитров. Данных о внешних пользователях пока нет.
