# Evidence and technical status / Результаты и состояние

Snapshot: 2026-12-26. Evidence is dated and limited. This repository contains documentation, not the executable implementation or audit archive.

## English

- **Original Constitution.** Version 0.2, adopted 3 November 2026; exact recovered bytes, SHA-256 `2168f911c568d4404db9f0443bd32321e13f9e0b40026623998b949cdfc27d4c`. The original internal status line is retained. The complete historical Git lineage has not been independently recovered in this review.
- **Core prototype.** A Python prototype with core policy, memory, knowledge, model adapters, agent and interface components exists privately. A local audit reported 738 successful tests on Windows / Python 3.12.10 on a separate copy. An independent Linux / Python 3.13.5 check failed (395 discovered entries, 3 failures, 57 errors); portability and missing export dependencies remain constraints. These runs differ in discovery and environment; they cannot be compared as pass percentages.
- **Security and reproducibility.** Process containment tests are not proof of OS sandboxing or complete security. A clean minimal demo, compatibility contract and independent review are prerequisites for releasing application code. Unresolved vulnerability details, runtime data and private archival materials are not published.
- **SOCIOWATCH-001.** A standalone executed synthetic benchmark (10 tests passed on Python 3.12.16; repeat CSV identical) examined sampling composition and exact-ID repost distortion. No real people, text, profiles or scraped material. A fixed reference weighting plus deduplication reduced a specific artificial false signal.

| Synthetic scenario (200 paired replicates each) | True change | Raw mean change | Corrected mean change |
| --- | ---: | ---: | ---: |
| Composition only | 0 pp | +12.0 pp | −0.1 pp |
| Reposts only | 0 pp | +32.9 pp | +0.2 pp |
| Composition + reposts | 0 pp | +41.5 pp | +0.3 pp |
| Planted shift masked by composition | +15 pp | +3.1 pp | +15.3 pp |

The figures concern an idealized simulation only. They are not validated mood or stress estimates, novelty claims or real-world detection accuracy. The experiment code is not released in this snapshot; independent reproduction from this repository is not yet possible.

Next: public review of the constitutional principles; independently reproducible minimal local demonstration; interoperability test with a replaceable inference backend; separately review release rights and safety for each experiment.

## Русский

- **Конституция:** версия 0.2, принята 03.11.2026. Исходные байты восстановлены, хеш указан выше, оригинальная строка статуса сохранена. Полная историческая цепочка Git не подтверждена независимой проверкой.
- **Прототип:** закрытая реализация на Python с ядром политики, памятью, знаниями, адаптерами моделей, агентом и интерфейсом. Локальный аудит сообщил о 738 успешных тестах на Windows / Python 3.12.10 в отдельной копии. Независимая проверка Linux / Python 3.13.5 не прошла: 395 обнаруженных записей, 3 failures, 57 errors. Различаются условия и обнаружение тестов, сравнение процентов прохождения некорректно.
- **Безопасность:** проверенный жизненный цикл процессов не равен полной песочнице ОС. Прежде чем открывать исходники, необходимы воспроизводимая демонстрация, проверка переносимости и отдельное ревью. Технические детали незакрытых проблем и приватные данные не публикуются.
- **SOCIOWATCH-001:** отдельный синтетический эксперимент, 10 успешных тестов и повторно идентичный CSV. При неизменном искусственном сигнале сырая доля могла вырасти на 41,5 процентного пункта из-за смеси источников и повторов, а после коррекции — на 0,3 п.п. При искусственном реальном сдвиге +15 п.п., замаскированном изменением состава, коррекция дала +15,3 п.п. Это только результаты идеализированной симуляции, не оценка настроения людей. Код не опубликован здесь, независимое воспроизведение пока невозможно.

Дальше: рецензирование Конституции, минимальная воспроизводимая демонстрация локального ядра, эксперимент заменяемости модели и отдельная проверка безопасности и прав на распространение каждого артефакта.
