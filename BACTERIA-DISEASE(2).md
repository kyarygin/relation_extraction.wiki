### Группы отношений

1. Бактерия вызывает/усугубляет болезнь

2. Бактерия оказывает протекторное действие при болезни

3. Представленность бактерии положительно коррелирует с болезнью

4. Представленность бактерии отрицательно коррелирует с болезнью

### Паттерны
* **Паттерн 1**
```
[B] → ... → [ABUND_WORD] →...→ [D]
                ⤷[POS_QUAL|NEG_QUAL]
```
Паттерн для групп отношений 3, 4

ABUND_WORD - слово, однокоренное с одним из следующих: _presence, abundance, prevalence, amount, occurrence, richness, proportion, incidence, quantity, fraction, portion, percentage, carriage, number_

POS_QUAL - слово, однокоренное с одним из следующих: _increase, high, greater, enhanced, elevated, higher, larger_

NEG_QUAL - слово, однокоренное с одним из следующих: _reduce, lower, diminish, decreased, less, smaller_

* **Паттерн 2**
```
[B] → (0-2 nodes) → [INCREASE|DECREASE] →...→ [D]
```
Паттерн для групп отношений 3, 4

INCREASE - слово, однокоренное с _increase_

DECREASE - слово, однокоренное с _decrease_
