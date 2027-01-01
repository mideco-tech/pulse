<p align="center">
  <a href="https://pulse.mideco.dev/"><img src="https://pulse.mideco.dev/pulse-mideco.svg" width="360" alt="Pulse от MiDeCo"></a>
</p>

<p align="center">
  <strong>Независимый homebrew-проект для Nintendo Switch 2</strong><br>
  <a href="README.md">English</a> · <a href="https://pulse.mideco.dev/">Сайт проекта</a> · <a href="docs/testing.ru.md">Результаты тестов</a>
</p>

## Pulse Builder T110 RC2a

**[Скачать открытую тестовую версию на GitHub](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a)** · [Как собрать](docs/build.ru.md) · [Сообщить об ошибке](https://github.com/mideco-tech/pulse/issues/new/choose)

Pulse – независимый проект MiDeCo для запуска *Forza Horizon* (2012) на Nintendo Switch 2. Pulse Builder собирает личную версию приложения на твоём компьютере из локальных файлов.

**Где взять проект C++?** При сборке версии для ПК лаунчер FH1-ReImagined 0.5.0 сам создаёт нужные файлы из твоей копии игры. Писать код не нужно. Для RC2a мы проверили базовую версию без Title Update 4. Pulse использует полученный проект и файлы эффектов из игры. Если у тебя уже есть нативный проект T110, он тоже подойдёт. [Как подготовить проект и какую папку выбрать](docs/build.ru.md).

1. На [странице релиза](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a) в разделе **Assets** выбери **`Pulse-Builder-T110-RC2a.zip`**. Автоматические архивы GitHub с пометкой Source code содержат документацию. Исходники сборщика, Kit, инструкции и лицензии лежат в именном ZIP.
2. [Сверь контрольную сумму и проверь файлы](docs/build.ru.md). Для проверки достаточно Python 3.11 или новее. Интернет и Docker на этом этапе не требуются.
3. После успешной проверки собери приложение с помощью Git и локального Docker с Buildx. До запуска на консоли сделай резервную копию `/switch/pulse/`.
4. [Перенеси файлы на microSD](docs/build.ru.md#5-куда-копировать-файлы-на-switch-2). Скопируй `pulse-t110.nro` как `/switch/pulse-t110-rc2a.nro`, а содержимое своей папки игры с `default.xex` и `media` в `/switch/pulse/game_root/`. Оставь `build-report.json` на ПК. Для запуска нужен KaiHEN.

**Что проверили.** Собрали RC2a на Windows из совместимого проекта для ПК, запустили на Switch 2 и проехали короткий участок. Полная сборка на macOS и Linux пока экспериментальная. [Результаты и известные ограничения](docs/testing.ru.md).

## На консоли

- **Первая поездка.** Pulse готовит известные графические конвейеры Vulkan до начала движения и запоминает новые по мере игры.
- **Портативный режим и док.** Есть профили рендеринга в 720p и 1080p. Активный профиль зависит от источника питания и настроек.
- **Управление.** Удерживай **L + R** и нажми **+**, чтобы открыть меню Pulse и выбрать раскладку кнопок. Игра продолжит идти, поэтому сначала припаркуйся.
- **Дополнительные функции.** Boost может запросить повышенные частоты. Генерация кадров по умолчанию выключена. Для неё требуется отдельный лицензируемый компонент.

## Благодарности

Спасибо Dyotson и всем участникам [FH1-ReImagined](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined) за открытый код и лаунчер для ПК. Для Pulse мы адаптировали [их инструменты](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/tree/b074b1c59a0c667cbf158cf36735b1dbf9de8c5f/tools) для чтения графических эффектов и подготовки данных для Vulkan. В архиве сборщика список изменений находится в `Kit/warm/SOURCE.md`, а [уведомление авторов](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/blob/b074b1c59a0c667cbf158cf36735b1dbf9de8c5f/NOTICE.md) сохранено в `Kit/notices/FH1-ReImagined.md`.

## Обратная связь и лицензия

Сообщить об ошибке [сборщика](https://github.com/mideco-tech/pulse/issues/new?template=builder.md) или [приложения на консоли](https://github.com/mideco-tech/pulse/issues/new?template=gameplay.md) можно на русском или английском. Укажи версию и шаги для повтора. Не прикладывай исходники игры, игровые файлы, личные сборки, сохранения, сторонние библиотеки или полные журналы.

Оболочка RC2a и Pulse Kit распространяются по **GNU GPL версии 3**. Условия и уведомления об авторстве находятся в `LICENSE`, `TERMS.md` и `Kit/LICENSE.md` внутри ZIP. Игра, преобразованный игровой код, готовый NRO и Lossless.dll в архив не входят. Используй только материалы, которые ты вправе использовать и адаптировать. Лицензия сборщика не передаёт права на игру, товарные знаки и распространение личной сборки.

MiDeCo выпускает Pulse самостоятельно. Упоминание Microsoft, Nintendo и FH1-ReImagined не означает, что они одобряют проект.

## Поддержать Pulse

Участие в тесте бесплатное. По желанию можно поддержать MiDeCo и помочь с разработкой и тестированием новых версий.

<p>
  <a href="https://boosty.to/mideco/posts/8d9eced5-4587-47d5-a25e-163d004f60e9"><img src="docs/support/boosty.svg" width="144" height="44" alt="Поддержать на Boosty"></a>
  <a href="https://web.tribute.tg/d/XX4"><img src="docs/support/tribute-rub.svg" width="144" height="44" alt="Поддержать на Tribute в рублях"></a>
</p>

<details>
<summary><strong>Поддержать криптовалютой</strong></summary>

Выбери монету и отправляй её только в указанной сети. Перед переводом сверь адрес в кошельке.

**Bitcoin (BTC)** · Сеть Bitcoin

```text
bc1qnqcc3vqmkc9jkev7suuypaphre35appau5gell
```

**Ethereum (ETH)** · Сеть Ethereum Mainnet

```text
0x05061Fc8Cf5A2Df093C49bf1c89E6716Bb974A9f
```

**Solana (SOL)** · Сеть Solana

```text
7925obZAL1uaXzzBT82qPYjBawaTD1UWR1isQYLkoH2B
```

**Tether (USDT)** · Сеть TRON (TRC-20)

```text
TSMK3dA9XGZ27HnmsFPvccEiuMVvhvAhjB
```

</details>
