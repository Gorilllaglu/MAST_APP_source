# Таймеры «Монитор»: stable time vs системное время (18.1.0.5)

Дата: 07.12.2026. Объект: `ru.niisokb.mcc` 18.1.0.5 (MAST + динамика на стенде sb-test, kit 751). Продукт вне BB-скоупа — внутренний аудит.

Разбор по вопросу SUAW-4899: механизм «stable time» в клиенте есть, но покрывает не все таймеры. Ниже — какие параметры на stable time, какие на системном (wall-clock), риски и возможность перевода.

---

## 0. Как устроен stable time

- `grhxxvFLyCBo.SggcKkEamElb()` = `System.currentTimeMillis() − timeOffset` — «стабильное» время.
- `timeOffset` хранится в prefs (`StableTimeDataSourceImpl`, ключи `startSystemTimeInMillis`, `timeOffset`).
- Компенсация: `TimeChangedReceiverImpl` (ресивер регистрируется **динамически**, в манифесте `ACTION_TIME_CHANGED` нет) по событию смены времени считает `bootEpoch = System.currentTimeMillis() − SystemClock.elapsedRealtime()`, сравнивает с сохранённым `startSystemTimeInMillis`, добавляет разницу к `timeOffset` и шлёт на сервер `EventTimeChanged(old, new)`.
- Итог: смена часов, **наблюдённая живым процессом**, компенсируется; stable-таймеры не двигаются.

Ограничения механизма:
1. Смена времени, пока процесс не работает (устройство выключено/приложение убито), компенсируется только при следующем событии `ACTION_TIME_CHANGED`; до этого stable-таймеры «плывут».
2. `timeOffset` в обычных prefs — при root подделывается.
3. Офсет — единственная точка; нет клампинга дедлайнов (сдвиг назад может «продлить» таймер сверх таймаута).
4. Планировщик (`MonitorTimer`/`fLzwPEOeaZSb`) работает на монотонном `elapsedRealtime` (`scheduledAt`) — сам сдвиг часов задачу не двигает, но якорь и пересчёт остатка — wall-clock, если таймер не на stable time.

---

## 1. Что переведено на stable time

| Параметр / таймер | Класс | Комментарий |
|---|---|---|
| Выход из киоска по паролю: счётчик неудачных попыток, `stableTimeNextAttempt` | `ExitKioskByPasswordAttemptsConfig`, `quqZNLiIxVBM`, `rxpsiQMxNGul`, `iYHRTSsbdAmX`, `qvMRDsjfzJzX`, `gaWwQKNMwbGz`, `svfmvpPcJMTi`, `LLRghNCKWJwA` | задержка/блокировка после попыток не обходится переводом часов |
| Отложенная установка приложений (`delayMinutes`, `installTimeStampMillis`) | `LydMbiTOffag`, `ULGMsEBPUNPZ`, `KPqjCzvTeXZS` | срок отложенной установки |
| TTL состояний очереди команд (30 с и др.) | `SsCommandRequestExecutorImpl`, `SsCommandResponseRepositoryImpl` | окно ожидания ответа/подтверждения |
| `updateTimestamp` assignable-холдеров | `AssignableHolder`, `iLzVWaxJyCei` | метки применения назначений |

## 2. Что НЕ переведено (и это дедлайны)

### 2.1 Autodisable — локальное отключение/очистка при отсутствии связи (SUAW-4899)

- Профиль типа 58 «Настройки автоматического отключения Android»: `autoWipeEnabled`, `autoWipeTimeout` (дни, min 3, max 2147483647), `autoWipeType` (`control_off` | `wipe`).
- `AutoDisableSupervisorImpl` (`IUwEiIupSAeo`): при потере связи пишет `disconnect_countdown_started_at = System.currentTimeMillis()`; считает `delay = autoWipeTimeout − (now − started)`; таймер ставится на `max(delay, 3 ч)`; при срабатывании `fYOLCLezTDjK` сразу ставит `MonitorLifecyclePhase.Disable(wipe, null)` без повторной проверки остатка. При восстановлении связи таймер отменяется.
- Риски: сдвиг вперёд → досрочный retire/wipe (DoS, потеря данных); сдвиг назад → отсрочка на любой срок (устройство без сети не очищается — обход политики).
- Динамика 07.12: профиль 3 дня, сеть выключена → `delay=259200000`; часы +2 дня и рестарт агента → `delay=86126359` (3 дня → 23,9 ч). Клампа нет.
- Перевод: **возможен**, самый простой. Заменить `currentTimeMillis` на stable time в записи якоря и расчёте, добавить `clamp(remaining, 0, timeout)`, миграцию старого ключа, re-check в колбэке (иначе до 3 ч опоздания из-за `max(delay, 3 ч)`).

### 2.2 Reconnect-later — отложенное переподключение (команда 23)

- `CommandReconnectLater`: `NextConnectTime = System.currentTimeMillis() + timesleep·1000` (prefs `NextConnectTime`/`NextConnectWait`/`NextConnectDisconnected` в `monitor_config.xml`); до этого времени агент не поднимает канал команд.
- Риски: сдвиг назад продлевает «немоту» устройства сверх заданного; в связке с отсутствием верхней границы (C-56) — канал управления теряется на произвольный срок; сдвиг вперёд — ранний возврат.
- Перевод: **возможен** (stable time для `NextConnectTime`, миграция старого значения, верхняя граница значения — отдельно, C-56).

### 2.3 Авто-перезагрузка (AutoReboot)

- Профиль 65 «Настройки автоперезагрузки Android»; `PlannedReboot(rebootTime)`; `AutoRebootHandlerImpl` (AlarmManager, RTC — wall-clock); `UpdateRebootTimeUseCaseImpl` пересчитывает `reboot_time = currentTimeMillis − elapsedRealtime` при смене времени (переякоривание расписания по новым часам).
- Риски: сдвиг назад → ребут «уезжает», обновления/политики не применяются вовремя; сдвиг вперёд → внезапный ребут в рабочее время (прерывание сессий, саботаж).
- Перевод: **частично**. Расписание привязано к локальному времени суток (02:00) — полностью на stable time нельзя. Гибрид: «остаток до ребута» по stable time + ограничители (при сдвиге назад больше X — ребут не позже N часов; при сдвиге вперёд — не раньше минимального интервала).

### 2.4 TOTP — код разблокировки

- `EmployeeTotpSupervisorImpl`, `TotpLauncherImpl`, окно 1 ч (`totp.unlockPeriodMinutes`), HMAC-SHA1 от времени, счётчик попыток локальный.
- Риски: сдвиг часов → код из консоли не подходит (DoS разблокировки) или старый код остаётся валидным в расширенном окне (replay в пределах сдвига).
- Перевод: **нет** (по природе). Правильно: серверный якорь времени и предупреждение/запрет при большом расхождении; `EventTimeChanged` уже уходит на сервер.

### 2.5 Рабочее расписание (work schedule)

- `CheckIsWorkTimeUseCaseImpl` — попадает ли «сейчас» в рабочие интервалы.
- Риски: сдвиг часов позволяет «выпасть» из рабочих часов (сбор/телеметрия не идут) или наоборот.
- Перевод: **нет смысла** (фильтр по времени суток); нужна серверная сверка.

## 3. Что переводить не надо (метки и измерения)

Остальные `System.currentTimeMillis()` — метки событий/журналов/инвентаря, `durationMs` в remote control/projection (`SBVsfKsYdYRO`, `wVXLAJxyRbOX`), статистика разблокировок (`SkfJoBiIMTbj`), звонки (`YkotKfDNcpSz` — там правильно: `startTime` wall-clock для события, `realStartTime = elapsedRealtime` для длительности), UI-метки. Искажение при подмене часов лечится серверной нормализацией и событием `EventTimeChanged`.

## 4. Сводка

| Таймер | Часы | Риск без перевода | Переводим? |
|---|---|---|---|
| Autodisable | wall | досрочный retire/wipe или бесконечная отсрочка | Да (просто; + клампы, миграция, re-check) |
| Reconnect-later | wall | устройство дольше/меньше заданного вне управления | Да |
| Auto reboot | wall | сдвиг окна ребута, пропуск/саботаж | Частично (гибрид + ограничители) |
| TOTP | wall (по природе) | DoS разблокировки / расширение окна | Нет (серверный якорь) |
| Work schedule | wall (по природе) | «выпадение» из рабочих часов | Нет (серверная сверка) |

**Вывод:** stable time — подходящая основа, но SUAW-4899 не закрыт (autodisable не переведён). Минимальный фикс: перевести autodisable и reconnect-later, добавить клампинг, fail-closed при обнаруженной подмене часов, серверный якорь времени и защищённое хранилище якоря; авто-ребут — только гибридно.
