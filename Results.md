# Результаты экспериментов PandaPickCube

Результаты лабораторной работы № 2. Сводные показатели сверены с таблицей «Сравнительная таблица» в [отчёте](Отчет_ЛР2.docx) и журналами `results_local/*/inference_results.txt`. Дополнительно приведены все тестовые эпизоды и сохранённые итоговые метрики обучения.

## Условия экспериментов

Задача — перенос куба манипулятором Franka Panda к цели. Алгоритм — PPO, runner — `OnPolicyRunner` из `rsl_rl`, архитектура политики и оценщика — MLP с тремя скрытыми слоями 512, 256 и 128 и активацией ELU.

| Параметр | Значение |
|---|---|
| Итерации обучения | 1001; итоговый чекпойнт `model_1000.pt` |
| Начальный learning_rate | 0,001; расписание adaptive |
| Шаги на среду за итерацию | 40 |
| Период сохранения | 50 итераций |
| Seed обучения | 1 |
| Seed оценки по runner | 42; для эпизода используется seed + номер эпизода с нуля |
| Тестовые эпизоды | 10 на эксперимент |
| Критерий успеха | Расстояние от куба до цели в конце эпизода < 0,05 м |
| Критерий захвата | Максимальная высота куба за эпизод > 0,2 м |

Параметры обучения подтверждаются сохранёнными `config.json`. Число сред, изменения весов и seed оценки заданы в [run_local_experiments.py](run_local_experiments.py); отдельного журнала фактических команд запуска нет. Исходные веса 8,0 и 0,3 приведены в отчёте; runner меняет только указанные веса.

| Эксперимент | num_envs | box_target | robot_target_qpos |
|---|---:|---:|---:|
| baseline | 4096 | 8,0 | 0,3 |
| num_envs_256 | 256 | 8,0 | 0,3 |
| box_target_strong | 4096 | 40,0 | 0,3 |
| qpos_strong | 4096 | 8,0 | 30,0 |
| box_target_4 | 4096 | 4,0 | 0,3 |

## Сводные результаты тестирования

| Эксперимент | Success Rate | Средняя награда тестирования | Захваты |
|---|---:|---:|---:|
| Baseline (`baseline`) | 10/10 (100 %) | 1523,25 | 10/10 |
| Num Envs 256 (`num_envs_256`) | 0/10 (0 %) | 688,46 | 0/10 |
| Box Target Strong (`box_target_strong`) | 10/10 (100 %) | 1523,77 | 10/10 |
| Qpos Strong (`qpos_strong`) | 0/10 (0 %) | 106,80 | 0/10 |
| Box Target 4 (`box_target_4`) | 10/10 (100 %) | 1519,59 | 10/10 |

Средние награды взяты из итоговых строк журналов, где они рассчитаны до округления значений отдельных эпизодов. Все пять строк совпадают с отчётом.

В `inference.py` среда оценки создаётся с параметрами по умолчанию: изменённые при обучении веса награды из runner при оценке не передаются. Поэтому здесь отдельно приведены награды тестирования и обучения. Для оценки выполнения задачи используется Success Rate.

## Результаты по каждому эпизоду

### Baseline

Источники: [журнал](results_local/baseline/inference_results.txt), [видео](results_local/baseline/inference.mp4), [модель](results_local/baseline/model_1000.pt), [конфигурация](results_local/baseline/config.json).

| Эпизод | Награда | Захват | Успех | Расстояние до цели, м |
|---|---:|---|---|---:|
| 1 | 1509,96 | Да | Да | 0,008 |
| 2 | 1554,50 | Да | Да | 0,005 |
| 3 | 1523,71 | Да | Да | 0,003 |
| 4 | 1330,11 | Да | Да | 0,019 |
| 5 | 1600,72 | Да | Да | 0,006 |
| 6 | 1577,87 | Да | Да | 0,009 |
| 7 | 1514,11 | Да | Да | 0,006 |
| 8 | 1444,00 | Да | Да | 0,016 |
| 9 | 1575,09 | Да | Да | 0,004 |
| 10 | 1602,43 | Да | Да | 0,008 |

Итого: захваты 10/10, успехи 10/10, средняя награда 1523,25.

### Num Envs 256

Источники: [журнал](results_local/num_envs_256/inference_results.txt), [видео](results_local/num_envs_256/inference.mp4), [модель](results_local/num_envs_256/model_1000.pt), [конфигурация](results_local/num_envs_256/config.json).

| Эпизод | Награда | Захват | Успех | Расстояние до цели, м |
|---|---:|---|---|---:|
| 1 | 819,46 | Нет | Нет | 0,228 |
| 2 | 671,72 | Нет | Нет | 0,387 |
| 3 | 634,23 | Нет | Нет | 0,425 |
| 4 | 682,67 | Нет | Нет | 0,373 |
| 5 | 665,29 | Нет | Нет | 0,397 |
| 6 | 740,27 | Нет | Нет | 0,298 |
| 7 | 678,65 | Нет | Нет | 0,363 |
| 8 | 653,16 | Нет | Нет | 0,436 |
| 9 | 672,06 | Нет | Нет | 0,389 |
| 10 | 667,10 | Нет | Нет | 0,384 |

Итого: захваты 0/10, успехи 0/10, средняя награда 688,46.

### Box Target Strong

Источники: [журнал](results_local/box_target_strong/inference_results.txt), [видео](results_local/box_target_strong/inference.mp4), [модель](results_local/box_target_strong/model_1000.pt), [конфигурация](results_local/box_target_strong/config.json).

| Эпизод | Награда | Захват | Успех | Расстояние до цели, м |
|---|---:|---|---|---:|
| 1 | 1530,31 | Да | Да | 0,005 |
| 2 | 1586,44 | Да | Да | 0,006 |
| 3 | 1496,20 | Да | Да | 0,007 |
| 4 | 1335,74 | Да | Да | 0,014 |
| 5 | 1601,40 | Да | Да | 0,007 |
| 6 | 1606,76 | Да | Да | 0,008 |
| 7 | 1523,00 | Да | Да | 0,004 |
| 8 | 1399,80 | Да | Да | 0,007 |
| 9 | 1552,43 | Да | Да | 0,009 |
| 10 | 1605,64 | Да | Да | 0,010 |

Итого: захваты 10/10, успехи 10/10, средняя награда 1523,77.

### Qpos Strong

Источники: [журнал](results_local/qpos_strong/inference_results.txt), [видео](results_local/qpos_strong/inference.mp4), [модель](results_local/qpos_strong/model_1000.pt), [конфигурация](results_local/qpos_strong/config.json).

| Эпизод | Награда | Захват | Успех | Расстояние до цели, м |
|---|---:|---|---|---:|
| 1 | 107,01 | Нет | Нет | 0,228 |
| 2 | 105,76 | Нет | Нет | 0,387 |
| 3 | 110,28 | Нет | Нет | 0,425 |
| 4 | 108,98 | Нет | Нет | 0,373 |
| 5 | 101,43 | Нет | Нет | 0,397 |
| 6 | 107,34 | Нет | Нет | 0,298 |
| 7 | 105,10 | Нет | Нет | 0,363 |
| 8 | 108,34 | Нет | Нет | 0,436 |
| 9 | 113,36 | Нет | Нет | 0,389 |
| 10 | 100,36 | Нет | Нет | 0,384 |

Итого: захваты 0/10, успехи 0/10, средняя награда 106,80.

### Box Target 4

Источники: [журнал](results_local/box_target_4/inference_results.txt), [видео](results_local/box_target_4/inference.mp4), [модель](results_local/box_target_4/model_1000.pt), [конфигурация](results_local/box_target_4/config.json).

| Эпизод | Награда | Захват | Успех | Расстояние до цели, м |
|---|---:|---|---|---:|
| 1 | 1498,44 | Да | Да | 0,002 |
| 2 | 1577,77 | Да | Да | 0,006 |
| 3 | 1536,57 | Да | Да | 0,007 |
| 4 | 1305,11 | Да | Да | 0,041 |
| 5 | 1517,11 | Да | Да | 0,008 |
| 6 | 1626,34 | Да | Да | 0,002 |
| 7 | 1534,46 | Да | Да | 0,005 |
| 8 | 1435,99 | Да | Да | 0,014 |
| 9 | 1575,46 | Да | Да | 0,005 |
| 10 | 1588,63 | Да | Да | 0,011 |

Итого: захваты 10/10, успехи 10/10, средняя награда 1519,59.

## Метрики обучения из TensorBoard

Ниже — последние значения скалярных метрик каждого сохранённого журнала. Это показатели обучения; средняя награда из них не подменяет среднюю награду тестирования в сводной таблице. Числа округлены до 6 значащих цифр. Теги с `/time` повторяют награду и длину эпизода по временной оси.

### baseline

Журнал: [events.out.tfevents.1795855231.316cdc4f18b1.1.0](results_local/baseline/events.out.tfevents.1795855231.316cdc4f18b1.1.0).

| Метрика | Последний шаг | Значение |
|---|---:|---:|
| `Episode/box_target` | 1000 | 0.726072 |
| `Episode/gripper_box` | 1000 | 0.891907 |
| `Episode/no_floor_collision` | 1000 | 0.987817 |
| `Episode/out_of_bounds` | 1000 | 6.10352e-06 |
| `Episode/robot_target_qpos` | 1000 | 0.338533 |
| `Loss/value` | 1000 | 46.0432 |
| `Loss/surrogate` | 1000 | -0.00335426 |
| `Loss/entropy` | 1000 | -25.0323 |
| `Optimizer/learning_rate` | 1000 | 0.000173415 |
| `Model/mean_policy_std` | 1000 | 5.85148 |
| `Performance/steps_per_second` | 1000 | 57809 |
| `Performance/collection_time` | 1000 | 2.55404 |
| `Performance/learning_time` | 1000 | 0.280102 |
| `Training/mean_reward` | 1000 | 1427.24 |
| `Training/mean_episode_length` | 1000 | 149.41 |
| `Training/mean_reward/time` | 3055 | 1427.24 |
| `Training/mean_episode_length/time` | 3055 | 149.41 |

### num_envs_256

Журнал: [events.out.tfevents.1795858874.316cdc4f18b1.1.1](results_local/num_envs_256/events.out.tfevents.1795858874.316cdc4f18b1.1.1).

| Метрика | Последний шаг | Значение |
|---|---:|---:|
| `Episode/box_target` | 1000 | 0.076851 |
| `Episode/gripper_box` | 1000 | 0.906823 |
| `Episode/no_floor_collision` | 1000 | 0.960742 |
| `Episode/out_of_bounds` | 1000 | 0 |
| `Episode/robot_target_qpos` | 1000 | 0.287471 |
| `Loss/value` | 1000 | 2.97004 |
| `Loss/surrogate` | 1000 | -0.00601268 |
| `Loss/entropy` | 1000 | -16.3105 |
| `Optimizer/learning_rate` | 1000 | 7.59375e-05 |
| `Model/mean_policy_std` | 1000 | 1.86767 |
| `Performance/steps_per_second` | 1000 | 9568 |
| `Performance/collection_time` | 1000 | 0.838189 |
| `Performance/learning_time` | 1000 | 0.231997 |
| `Training/mean_reward` | 1000 | 671.162 |
| `Training/mean_episode_length` | 1000 | 150 |
| `Training/mean_reward/time` | 1341 | 671.162 |
| `Training/mean_episode_length/time` | 1341 | 150 |

### box_target_strong

Журнал: [events.out.tfevents.1795860549.316cdc4f18b1.1.2](results_local/box_target_strong/events.out.tfevents.1795860549.316cdc4f18b1.1.2).

| Метрика | Последний шаг | Значение |
|---|---:|---:|
| `Episode/box_target` | 1000 | 0.738258 |
| `Episode/gripper_box` | 1000 | 0.883605 |
| `Episode/no_floor_collision` | 1000 | 0.989825 |
| `Episode/out_of_bounds` | 1000 | 1.83105e-05 |
| `Episode/robot_target_qpos` | 1000 | 0.27153 |
| `Loss/value` | 1000 | 952.704 |
| `Loss/surrogate` | 1000 | -0.00485402 |
| `Loss/entropy` | 1000 | -25.3468 |
| `Optimizer/learning_rate` | 1000 | 0.000256289 |
| `Model/mean_policy_std` | 1000 | 5.94887 |
| `Performance/steps_per_second` | 1000 | 62167 |
| `Performance/collection_time` | 1000 | 2.37712 |
| `Performance/learning_time` | 1000 | 0.258352 |
| `Training/mean_reward` | 1000 | 4591.23 |
| `Training/mean_episode_length` | 1000 | 149.34 |
| `Training/mean_reward/time` | 2812 | 4591.23 |
| `Training/mean_episode_length/time` | 2812 | 149.34 |

### qpos_strong

Журнал: [events.out.tfevents.1795863667.316cdc4f18b1.1.3](results_local/qpos_strong/events.out.tfevents.1795863667.316cdc4f18b1.1.3).

| Метрика | Последний шаг | Значение |
|---|---:|---:|
| `Episode/box_target` | 1000 | 7.43535e-05 |
| `Episode/gripper_box` | 1000 | 0.0417093 |
| `Episode/no_floor_collision` | 1000 | 1 |
| `Episode/out_of_bounds` | 1000 | 0 |
| `Episode/robot_target_qpos` | 1000 | 0.995366 |
| `Loss/value` | 1000 | 0.169118 |
| `Loss/surrogate` | 1000 | 0.00330685 |
| `Loss/entropy` | 1000 | -2.04416 |
| `Optimizer/learning_rate` | 1000 | 7.59375e-05 |
| `Model/mean_policy_std` | 1000 | 0.498331 |
| `Performance/steps_per_second` | 1000 | 74113 |
| `Performance/collection_time` | 1000 | 1.91914 |
| `Performance/learning_time` | 1000 | 0.291511 |
| `Training/mean_reward` | 1000 | 4536.69 |
| `Training/mean_episode_length` | 1000 | 150 |
| `Training/mean_reward/time` | 2348 | 4536.69 |
| `Training/mean_episode_length/time` | 2348 | 150 |

### box_target_4

Журнал: [events.out.tfevents.1794927598.3cb1093b0bfa.517.4](results_local/box_target_4/events.out.tfevents.1794927598.3cb1093b0bfa.517.4).

| Метрика | Последний шаг | Значение |
|---|---:|---:|
| `Episode/box_target` | 1000 | 0.803183 |
| `Episode/gripper_box` | 1000 | 0.925776 |
| `Episode/no_floor_collision` | 1000 | 0.994159 |
| `Episode/out_of_bounds` | 1000 | 0 |
| `Episode/robot_target_qpos` | 1000 | 0.370756 |
| `Loss/value` | 1000 | 13.5899 |
| `Loss/surrogate` | 1000 | -0.00344448 |
| `Loss/entropy` | 1000 | 22.9958 |
| `Loss/learning_rate` | 1000 | 0.000384434 |
| `Policy/mean_std` | 1000 | 4.68516 |
| `Perf/total_fps` | 1000 | 81407 |
| `Perf/collection_time` | 1000 | 1.38681 |
| `Perf/learning_time` | 1000 | 0.625788 |
| `Train/mean_reward` | 1000 | 971.023 |
| `Train/mean_episode_length` | 1000 | 150 |
| `Train/mean_reward/time` | 1951 | 971.023 |
| `Train/mean_episode_length/time` | 1951 | 150 |

Журнал: [events.out.tfevents.1795866306.316cdc4f18b1.1.4](results_local/box_target_4/events.out.tfevents.1795866306.316cdc4f18b1.1.4).

| Метрика | Последний шаг | Значение |
|---|---:|---:|
| `Episode/box_target` | 38 | 0.00950548 |
| `Episode/gripper_box` | 38 | 0.656531 |
| `Episode/no_floor_collision` | 38 | 0.748145 |
| `Episode/out_of_bounds` | 38 | 0.000561523 |
| `Episode/robot_target_qpos` | 38 | 0.280894 |
| `Loss/value` | 38 | 306.65 |
| `Loss/surrogate` | 38 | -7.38669e-05 |
| `Loss/entropy` | 38 | -12.6985 |
| `Optimizer/learning_rate` | 38 | 0.00444444 |
| `Model/mean_policy_std` | 38 | 1.18658 |
| `Performance/steps_per_second` | 38 | 61139 |
| `Performance/collection_time` | 38 | 2.39913 |
| `Performance/learning_time` | 38 | 0.280629 |
| `Training/mean_reward` | 38 | 367.611 |
| `Training/mean_episode_length` | 38 | 133.61 |
| `Training/mean_reward/time` | 208 | 367.611 |
| `Training/mean_episode_length/time` | 208 | 133.61 |

В папке два журнала: один достигает итерации 1000, второй — только итерации 38. Они приведены раздельно, поскольку относятся к разным запускам. В журнале оценки указан исходный путь `/content/logs/box_target_4/model_1000.pt`; имеющаяся локальная копия находится в этой папке.

## Сохранённые файлы

Для всех пяти вариантов присутствуют `config.json`, итоговая модель `model_1000.pt`, журнал оценки `inference_results.txt`, видео `inference.mp4` и журналы TensorBoard.

| Эксперимент | Сохранённые чекпойнты | Журналы TensorBoard |
|---|---|---:|
| baseline | `model_0.pt`, `model_50.pt`, `model_100.pt`, `model_150.pt`, `model_200.pt`, `model_250.pt`, `model_300.pt`, `model_350.pt`, `model_400.pt`, `model_450.pt`, `model_500.pt`, `model_550.pt`, `model_600.pt`, `model_650.pt`, `model_700.pt`, `model_750.pt`, `model_800.pt`, `model_850.pt`, `model_900.pt`, `model_950.pt`, `model_1000.pt` | 1 |
| num_envs_256 | `model_0.pt`, `model_50.pt`, `model_100.pt`, `model_150.pt`, `model_200.pt`, `model_250.pt`, `model_300.pt`, `model_350.pt`, `model_400.pt`, `model_450.pt`, `model_500.pt`, `model_550.pt`, `model_600.pt`, `model_650.pt`, `model_700.pt`, `model_750.pt`, `model_800.pt`, `model_850.pt`, `model_900.pt`, `model_950.pt`, `model_1000.pt` | 1 |
| box_target_strong | `model_0.pt`, `model_50.pt`, `model_100.pt`, `model_150.pt`, `model_200.pt`, `model_250.pt`, `model_300.pt`, `model_350.pt`, `model_400.pt`, `model_450.pt`, `model_500.pt`, `model_550.pt`, `model_600.pt`, `model_650.pt`, `model_700.pt`, `model_750.pt`, `model_800.pt`, `model_850.pt`, `model_900.pt`, `model_950.pt`, `model_1000.pt` | 1 |
| qpos_strong | `model_0.pt`, `model_50.pt`, `model_100.pt`, `model_150.pt`, `model_200.pt`, `model_250.pt`, `model_300.pt`, `model_350.pt`, `model_400.pt`, `model_450.pt`, `model_500.pt`, `model_550.pt`, `model_600.pt`, `model_650.pt`, `model_700.pt`, `model_750.pt`, `model_800.pt`, `model_850.pt`, `model_900.pt`, `model_950.pt`, `model_1000.pt` | 1 |
| box_target_4 | `model_0.pt`, `model_1000.pt` | 2 |

## Выводы

- Baseline, Box Target Strong и Box Target 4 доставили куб к цели во всех десяти тестовых эпизодах: Success Rate 100 %.
- При сокращении числа сред до 256 успешных эпизодов и захватов не было; средняя награда тестирования составила 688,46.
- При увеличении robot_target_qpos до 30,0 успешных эпизодов и захватов также не было; средняя награда тестирования составила 106,80.
- Изменение box_target до 40,0 или 4,0 сохранило результат 10/10. По доле успехов эти варианты равны baseline; десять эпизодов не подтверждают превосходство одного из них.

Новые запуски обучения и оценки для составления этого файла не выполнялись. Итоги соответствуют сохранённым результатам и отчёту.
