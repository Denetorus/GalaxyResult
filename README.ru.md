# GalaxyResult

[English](README.md)

Самостоятельная библиотека PHP 8.4+ для накопления результата операции. Пакет `denetorus/galaxy-result` использует PSR-4 и пространство имён `Galaxy\Result`. Для работы библиотеки достаточно PHP.

`GResult` хранит имя, данные и упорядоченные коллекции сообщений, предупреждений и ошибок. Записи можно явно копировать между результатами. Код результата берётся из первой текущей ошибки либо равен `0`, если ошибок нет. Предупреждения не меняют итог операции. Оформление и доставка принадлежат вызывающему приложению или внешним компонентам.

Полный контракт описан в [ADR-001](docs/adr/ADR-001-GalaxyResult.ru.md).

## Установка — 0.2.0

Версия **0.2.0** доступна через [Packagist](https://packagist.org/packages/denetorus/galaxy-result), включая `consoleCode` и `getConsoleCode()`. Выполните команду из каталога приложения с PHP 8.4+:

```text
composer require denetorus/galaxy-result:0.2.0
```

`composer.lock` фиксирует выбранную ревизию. Подключите `vendor/autoload.php` в приложении.

## Начало работы

> Примеры ниже описывают ещё не выпущенный API. Для версии 0.2.0 используйте [руководство тега](https://github.com/Denetorus/GalaxyResult/blob/v0.2.0/README.ru.md). Для запуска примеров установите зависимости рабочей копии через Composer.

Сохраните следующий PHP-файл рядом с каталогом `vendor` и запустите его:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Galaxy\Result\GResult;

$source = new GResult(name: 'Source');
$source->setData('processed', 2);
if ($source->getData('processed') !== 2) {
    throw new RuntimeException('Unexpected data');
}
echo $source->getBusinessCode(), PHP_EOL; // 0

$uid = $source->addError(2, 'Import interrupted');
$receiver = new GResult(name: 'Receiver');
$receiver->copyErrors($source);
$entry = $receiver->getEntry($uid);
if ($entry['uid'] !== $uid || $entry['originPath'] !== 'Receiver->Source') {
    throw new RuntimeException('Unexpected copied entry');
}
echo $receiver->getBusinessCode(), PHP_EOL; // 2
```

`hasData()` различает отсутствующий ключ и существующий `null`. Для существующего `null` метод `getData()` возвращает `null`. Чтение отсутствующего ключа или UID выбрасывает `OutOfBoundsException`.

Данные и context принимают plain values — `null`, bool, int, конечный float, string и массивы этих значений. Ссылки изолируются на входе и при выдаче снимков. Данные имеют отдельный бюджет лимитов от суммарного бюджета трёх коллекций записей. При нарушении типа или лимита операция отклоняется атомарно, сохраняя предыдущее состояние.

Коды предупреждений и ошибок должны быть положительными целыми числами. Код `<= 0` вызывает `InvalidArgumentException`. Самокопирование и коллизия UID при копировании вызывают `LogicException`. Копирование сохраняет UID и добавляет имя получателя к `originPath`.

## Бизнес-код и консольный код

Рабочий API использует следующие методы:

```text
addError(int $code, string $text, array $context = [], int $consoleCode = 1): string
getConsoleCode(): int
```

Последний необязательный параметр сохраняет прежние позиционные и именованные вызовы `addError`. Только снимки ошибок получают шестое поле в порядке `uid`, `originPath`, `text`, `code`, `context`, `consoleCode`. Сообщения и предупреждения сохраняют пять полей.

`consoleCode` — целое число от 1 до 255, default 1. `getBusinessCode()` возвращает бизнес-код первой текущей ошибки, а `getConsoleCode()` — консольный код той же ошибки. При пустых errors оба возвращают 0. `isSuccess()` зависит от коллекции errors. Удаление и очистка ошибок согласованно меняют оба агрегата. Изменение только `consoleCode` сохраняет бизнес-код, коллекцию записи, UID, порядок, originPath и `dataRevision`.

Добавление консольного кода вне диапазона выбрасывает `InvalidArgumentException` до мутации. Нативный параметр `int` следует правилам strictness вызывающего PHP-кода. `updateEntry()` принимает `consoleCode` только для errors и требует настоящий `int` в диапазоне без преобразования. Неверные значения и составные правки выбрасывают `InvalidArgumentException` атомарно с сохранением полного прежнего состояния.

`copyErrors()` сохраняет оба кода и UID и добавляет к `originPath` имя получателя. Копирование сохраняет источник. Перенос очищает соответствующую коллекцию после проверки обеих сторон. Новое поле расходует узел значения, а его ключ расходует строковые байты общего бюджета записей, поэтому записи возле прежних границ могут превысить лимит. Данные и их ревизия сохраняют независимые правила.

Вызывающий CLI-адаптер явно задаёт принадлежащий ему консольный статус. Для проверки рабочей копии сохраните этот пример в `examples/` внутри каталога приложения и запустите. Он выводит `1001`, `3` и `false`, затем проверяет скопированные коды, UID и происхождение `Receiver->Source`.

```php
<?php

declare(strict_types=1);

require dirname(__DIR__) . '/vendor/autoload.php';

use Galaxy\Result\GResult;

$source = new GResult(name: 'Source');
$uid = $source->addError(code: 1001, text: 'Command failed.', consoleCode: 3);
if ($source->getBusinessCode() !== 1001 || $source->getConsoleCode() !== 3 || $source->isSuccess() !== false) {
    throw new RuntimeException('Unexpected source codes');
}
echo $source->getBusinessCode(), PHP_EOL;
echo $source->getConsoleCode(), PHP_EOL;
echo json_encode($source->isSuccess(), JSON_THROW_ON_ERROR), PHP_EOL;

$receiver = new GResult(name: 'Receiver');
$receiver->copyErrors($source);
$entry = $receiver->getEntry($uid);
if ($receiver->getBusinessCode() !== 1001 || $receiver->getConsoleCode() !== 3 || $receiver->isSuccess() !== false
    || $entry['uid'] !== $uid || $entry['originPath'] !== 'Receiver->Source') {
    throw new RuntimeException('Unexpected copied error');
}
```

## Тесты

После установки dev-зависимостей командой `composer install` выполните из корня пакета:

```text
php vendor/bin/phpunit --configuration phpunit.xml
```

## Лицензирование

Библиотека распространяется по лицензии MIT. См. [LICENSE](LICENSE).

Методы `copyData()`, `copyMessages()`, `copyWarnings()` и `copyErrors()` сохраняют источник. Соответствующие методы `moveData()`, `moveMessages()`, `moveWarnings()` и `moveErrors()` очищают только перенесённые данные или коллекцию после успеха. Поле записи `uid` сохраняется.
