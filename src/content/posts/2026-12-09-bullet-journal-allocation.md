---
title: Notebook Allocation
tags: [python, code]
---

I use the [bullet journal](https://bulletjournal.com/) for work and want to start a new one for 2027. I would like to know how many pages I will have for each month once I have allocated the pages at the start and allowed 
for a double page spread for the start of each month. I thought this might be a good candidate for a python script that can take in the number of pages a book contains and the duration the journal is anticipated to 
contain (in months), it can subtract the fixed number of required pages then give a page number break down of where each month should start with a double-page spread on the left and right pages. E.g. Index on page 3, 
January page 4 & 5, February page 26 & 27, September 166 & 167. Even numbered pages are on the left and odd pages are on the right in a standard notebook reading from front to back in an official bullet journal branded 
notebook.

After the pages are allocated for the mandatory parts of the bullet journal method, I want to allocate pages according to the number of work days in each month for that year - Monday to Friday. If there are any left over 
pages I would like a page or two at the end of each week to be a review spread where I can summarise work done or coming up. I experimented with a monthly review as well as a weekly review but it meant that the journal 
was leaving too little space for weekly note taking. I relaxed this and only allocated space for weekly reviews at the end of each week. Weeks crossing a month boundary are split into separate review periods, so that each 
month remains self-contained.

```python
import argparse
import calendar
from datetime import date, timedelta


def months_from(year, month, count):
    if year < 1 or not 1 <= month <= 12 or count < 1:
        raise ValueError('Invalid starting date or duration')

    result = []

    for offset in range(count):
        y, m0 = divmod(year * 12 + month - 1 + offset, 12)
        m = m0 + 1
        if y > 9999:
            raise ValueError('Year exceeds supported range')
        last = date(y, m, calendar.monthrange(y, m)[1])
        cursor = date(y, m, 1)
        weeks = []
        while cursor <= last:
            end = min(cursor + timedelta(days=6 - cursor.weekday()), last)
            days = sum((cursor + timedelta(days=i)).weekday() < 5 for i in range((end-cursor).days + 1))
            if days:
                weeks.append((cursor, end, days))
            cursor = end + timedelta(days=1)
        result.append((y, m, weeks))
    return result


def apportion(total, weights):
    if total < 0 or not weights or sum(weights) == 0:
        raise ValueError('Cannot allocate available pages')

    weight_sum = sum(weights)
    allocated = [total * w // weight_sum for w in weights]
    order = sorted(range(len(weights)), key=lambda i: (-(total * weights[i] % weight_sum), i))

    for i in order[:total - sum(allocated)]:
        allocated[i] += 1

    return allocated


def page_range(start, count):
    return f'{start}-{start + count - 1}' if count > 1 else (str(start) if count else 'none')


def plan(total_pages, year=2027, month=1, duration=12):
    months = months_from(year, month, duration)
    weeks = [week for _, _, group in months for week in group]

    mandatory = 2 * duration + len(weeks)
    available = total_pages - 11
    if available < mandatory:
        raise ValueError(f'Need at least {11 + mandatory} pages for monthly spreads and weekly reviews')

    notes_total = available - mandatory
    minimum = 1 if notes_total >= len(weeks) else 0
    extras = apportion(notes_total - minimum * len(weeks), [w[2] for w in weeks])
    note_counts = [minimum + n for n in extras]

    # A monthly spread must start on an even page. If a month would end on an
    # odd page, add a blank alignment page *within* that month, paid for from
    # the notes budget. Iterate because reducing a note page can change parity.
    def build(counts):
        cursor = 12
        rows = []
        wi = 0
        for y, m, group in months:
            assert cursor % 2 == 0
            spread = (cursor, cursor + 1)
            cursor += 2
            detail = []
            for start, end, weekdays in group:
                n = counts[wi]
                notes_start = cursor
                cursor += n
                review_page = cursor
                cursor += 1
                detail.append((start, end, weekdays, notes_start, n, review_page))
                wi += 1
            alignment = None
            if cursor % 2:
                alignment = cursor
                cursor += 1
            rows.append((y, m, spread, detail, alignment))
        return rows, cursor

    # Determine parity padding while preserving one review page per week.
    # A month requires padding when its total notes + reviews is odd.
    # Allocate at most one padding page per month, iteratively reserving it.
    for _ in range(duration + 3):
        rows, end = build(note_counts)
        padding = sum(row[4] is not None for row in rows)
        target_notes = available - mandatory - padding
        if sum(note_counts) == target_notes:
            break
        if target_notes < 0:
            raise ValueError('Not enough pages to maintain facing monthly spreads')
        minimum = 1 if target_notes >= len(weeks) else 0
        note_counts = [minimum + n for n in apportion(target_notes - minimum * len(weeks), [w[2] for w in weeks])]
    else:
        # Fallback: remove note pages until all content fits; any spare is unused.
        while end - 1 > total_pages:
            i = max(range(len(note_counts)), key=lambda j: note_counts[j])
            if note_counts[i] == 0:
                raise ValueError('Notebook too small')
            note_counts[i] -= 1
            rows, end = build(note_counts)

    while end - 1 > total_pages:
        i = max(range(len(note_counts)), key=lambda j: note_counts[j])
        if note_counts[i] == 0:
            raise ValueError('Notebook too small')
        note_counts[i] -= 1
        rows, end = build(note_counts)

    return rows, end


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--pages', type=int, required=True, help='Last numbered page')
    parser.add_argument('--year', type=int, default=2027)
    parser.add_argument('--month', type=int, default=1)
    parser.add_argument('--months', type=int, default=12)
    args = parser.parse_args()

    try:
        rows, end = plan(args.pages, args.year, args.month, args.months)
    except ValueError as error:
        parser.error(str(error))

    print(f'Notebook: 1-{args.pages}; setup: 1-11 (symbols 2, index 4-7, future log 8-11)')
    print('Every week has one review page; monthly spreads start on even pages.\n')

    for y, m, spread, weeks, alignment in rows:
        print(f'{calendar.month_name[m]} {y}: monthly spread {spread[0]}-{spread[1]}, '
              f'{sum(w[2] for w in weeks)} weekdays, {sum(w[4] for w in weeks)} notes pages')
        for start, finish, weekdays, notes_start, notes_count, review_page in weeks:
            print(f'  {start:%d %b}-{finish:%d %b} ({weekdays} weekdays): '
                  f'notes {page_range(notes_start, notes_count)}; review {review_page}')
        if alignment is not None:
            print(f'  Alignment/extra notes: {alignment}')

    print(f'\nUnused pages: {page_range(end, args.pages - end + 1)}')
    print('Public holidays and leave are not excluded.')


if __name__ == '__main__':
    main()

```

Running this, I used the official bullet journal which contains 206 blank pages.

```bash
python bullet_journal_planner.py --pages 206 --year 2027 --month 1 --months 12
```
