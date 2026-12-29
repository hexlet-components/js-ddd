<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-ddd">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-ddd

[![CI](https://github.com/hexlet-components/js-ddd/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-ddd/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-ddd/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-ddd/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-ddd), образовательного проекта.

Пример предметной модели в духе Domain Driven Design: кинотеатр с залами, сеансами, билетами и деньгами.

## Зачем это нужно

Показать, как раскладывается предметная область, когда она перестаёт помещаться в один файл. Слои разведены намеренно:

- `models/` — сущности предметной области с их правилами;
- `repositories/` — хранение и поиск, отдельно от правил;
- `services/` — сценарии, которые складывают сущности в осмысленное действие («продать билет», «создать сеанс»);
- `lib/` — общая обвязка.

Ценность примера в границах между слоями: сущность не знает, где её хранят, а сценарий не лезет внутрь сущности.

## Запуск в браузере

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/hexlet-components/js-ddd?quickstart=1)

Кнопка открывает проект в редакторе GitHub Codespaces. Node.js, pnpm и зависимости ставятся сами при создании, это занимает несколько минут. Когда установка закончится, выполните в терминале `make test`.

## Запуск

```bash
make install
make test
```

Начинать чтение стоит с `src/services`: там видно, из чего собирается сценарий.
