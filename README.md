# Пека для Codex

Пека — жёлтый питомец с прищуром и широкой ухмылкой.

![Анимации Пеки](preview.gif)

## Установка в Codex CLI

Выполните из корня репозитория.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/pets"
cp -Rn peka "${CODEX_HOME:-$HOME/.codex}/pets/"
```

Откройте `/pets` в Codex и выберите **Пека**.

В папке `peka` лежат манифест и таблица спрайтов 1536 × 1872 с девятью анимациями. В `spritesheet-v2.png` сохранена полная таблица 1536 × 2288, включая 16 направлений взгляда.

[Документация Codex о питомцах](https://developers.openai.com/codex/pets?surface=cli)
