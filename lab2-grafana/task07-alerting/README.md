# Задание 7. Алертинг в Grafana + уведомления в Telegram

**Что делаем:** настраиваем правило алерта прямо в Grafana (без
Alertmanager из lab1), подключаем Telegram как канал уведомлений
и получаем настоящее сообщение от бота, когда «падает» экспортер.

**Зачем:** у Grafana есть собственный алертинг поверх любых
источников — не только Prometheus. Алерт без уведомления бесполезен:
покажем полный путь сигнала до телефона дежурного.

## Шаг 0. Заведите Telegram-бота (один раз)

1. В Telegram откройте **@BotFather** → `/newbot` → придумайте имя
   и username (должен кончаться на `bot`). Получите **токен** вида
   `123456:AAEhBOwe...`.
2. Напишите своему боту любое сообщение (иначе он не сможет писать
   первым — боты не пишут первыми).
3. Узнайте свой **chat_id**: откройте в браузере
   `https://api.telegram.org/bot<ТОКЕН>/getUpdates` и найдите
   `"chat":{"id": 123456789`. Это и есть chat_id.
   Для группы: добавьте бота в группу, напишите там сообщение —
   chat_id группы будет с минусом (`-100123...`).

## Шаг 1. Создайте правило

**Alerting → Alert rules → New alert rule**:

1. **Name:** `NodeDown`.
2. **Query:** источник Prometheus, запрос `up{job="node"}`.
3. **Reduce:** Last (последнее значение).
4. **Threshold:** IS BELOW 1 (т.е. цель не отвечает).
5. **Evaluation interval:** каждые 30s; **Pending period:** 1m.
6. Labels: `severity=critical` — по ней будем маршрутизировать.

Save.

## Шаг 2. Подключите Telegram как contact point

**Alerting → Contact points → Add contact point**:

- **Name:** `telegram-duty`;
- **Integration:** **Telegram**;
- **BOT Token:** токен из шага 0;
- **Chat ID:** ваш chat_id из шага 0.

Кнопка **Test** → в Telegram должно прийти тестовое сообщение.
Save contact point.

## Шаг 3. Маршрутизация (notification policy)

**Alerting → Notification policies → New child policy** у политики
по умолчанию:

- **Matching labels:** `severity` = `critical`;
- **Contact point:** `telegram-duty`.

Save. Теперь критичные алерты уходят в Telegram, остальные — по
умолчанию.

## Шаг 4. Спровоцируйте алерт

```bash
docker compose stop node-exporter
```

Следите за **Alerting → Alert rules**: `Normal` → `Pending`
(условие выполняется, но 1 минута ещё не вышла) → `Firing`.

При переходе в Firing в Telegram приходит уведомление от бота.
Откройте его — посмотрите, какие лейблы и аннотации внутри.

## Шаг 5. Почините

```bash
docker compose start node-exporter
```

Правило вернётся в `Normal`, а в Telegram придёт **resolved** —
инцидент закрылся.

**Вопросы письменно:**
1. Чем состояние Pending отличается от Firing?
2. В lab1/task10 алерт делали в Prometheus + Alertmanager, здесь —
   в Grafana. Чем подходы отличаются? Что будет с алертами и
   contact point'ами Grafana, если пересоздать контейнер без тома?
3. Зачем в политике маршрутизации лейбл `severity`, а не просто
   «все алерты в Telegram»?

## Результат

**В отчёт:** скриншот правила в состоянии Firing, скриншот сообщения
в Telegram (firing и resolved), ответы на вопросы.
