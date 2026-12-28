# nzvibe-universal

Русский | [English](README.en.md)

Удалённый профиль маршрутизации для Throne (nzvibe-universal), автообновляется из этого репозитория.

## Использование в Throne

1. Открой настройки маршрутизации, вкладку Route.
2. New -> Remote profile.
3. Вставь Raw-ссылку:

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/main/main.txt
```

4. Включи Auto update и сохрани.
5. Чтобы обновлялось по расписанию, включи ещё Subscription auto update и Auto update remote profiles в настройках Throne.

## Варианты

Три ветки, одни и те же пресеты правил, разные выходы и темп обновлений. В каждой ветке профиль лежит как `main.txt`:

- **nzVibe Universal Custom** (ветка `custom`) - страны не указаны: все правила, кроме direct, стоят на общий выход `proxy`, свои серверы указывай сам по каждому правилу. Этот вариант не меняется.

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/custom/main.txt
```

- **nzVibe Universal Stable** (ветка `stable`) - наша проверенная версия со странами. Обновляется только когда изменение из Regular себя показало.

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/stable/main.txt
```

- **nzVibe Universal Regular** (ветка `regular`) - наша версия со странами, обновляется регулярно; изменения сначала попадают сюда и переходят в Stable, когда всё работает хорошо.

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/regular/main.txt
```

## Файлы

- `main.txt` - профиль, который забирает Throne (`throne://route/...`).
- `throne-route.json` - тот же профиль в декодированном виде, для чтения и правок.

## Редактирование

Правь `throne-route.json`, перекодируй его в `main.txt`, запушь и нажми Update в Throne. Сам удалённый профиль внутри Throne при включённом Auto update не редактируется.

Здесь лежат только правила маршрутизации. Названия серверов в правилах должны совпадать с названиями в твоих подписках; ссылок на подписки и ключей в этом репозитории нет.

## Вклад

Есть подписка BlackToys и идеи по маршрутизации? Смотри [CONTRIBUTING.md](CONTRIBUTING.md).

## Серверы

Названия выходов в этом профиле взяты из подписки BlackToys: [BlackToysRobot в Telegram](https://t.me/BlackToysRobot?start=ref_u9RNVA47XY).
