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

Sample output:

```bash

Notebook: 1-206; setup: 1-11 (symbols 2, index 4-7, future log 8-11)
Every week has one review page; monthly spreads start on even pages.

January 2027: monthly spread 12-13, 21 weekdays, 8 notes pages
  01 Jan-03 Jan (1 weekdays): notes 14; review 15
  04 Jan-10 Jan (5 weekdays): notes 16; review 17
  11 Jan-17 Jan (5 weekdays): notes 18-19; review 20
  18 Jan-24 Jan (5 weekdays): notes 21-22; review 23
  25 Jan-31 Jan (5 weekdays): notes 24-25; review 26
  Alignment/extra notes: 27
February 2027: monthly spread 28-29, 20 weekdays, 8 notes pages
  01 Feb-07 Feb (5 weekdays): notes 30-31; review 32
  08 Feb-14 Feb (5 weekdays): notes 33-34; review 35
  15 Feb-21 Feb (5 weekdays): notes 36-37; review 38
  22 Feb-28 Feb (5 weekdays): notes 39-40; review 41
March 2027: monthly spread 42-43, 23 weekdays, 9 notes pages
  01 Mar-07 Mar (5 weekdays): notes 44-45; review 46
  08 Mar-14 Mar (5 weekdays): notes 47-48; review 49
  15 Mar-21 Mar (5 weekdays): notes 50-51; review 52
  22 Mar-28 Mar (5 weekdays): notes 53-54; review 55
  29 Mar-31 Mar (3 weekdays): notes 56; review 57
April 2027: monthly spread 58-59, 22 weekdays, 9 notes pages
  01 Apr-04 Apr (2 weekdays): notes 60; review 61
  05 Apr-11 Apr (5 weekdays): notes 62-63; review 64
  12 Apr-18 Apr (5 weekdays): notes 65-66; review 67
  19 Apr-25 Apr (5 weekdays): notes 68-69; review 70
  26 Apr-30 Apr (5 weekdays): notes 71-72; review 73
May 2027: monthly spread 74-75, 21 weekdays, 9 notes pages
  03 May-09 May (5 weekdays): notes 76-77; review 78
  10 May-16 May (5 weekdays): notes 79-80; review 81
  17 May-23 May (5 weekdays): notes 82-83; review 84
  24 May-30 May (5 weekdays): notes 85-86; review 87
  31 May-31 May (1 weekdays): notes 88; review 89
June 2027: monthly spread 90-91, 22 weekdays, 9 notes pages
  01 Jun-06 Jun (4 weekdays): notes 92-93; review 94
  07 Jun-13 Jun (5 weekdays): notes 95-96; review 97
  14 Jun-20 Jun (5 weekdays): notes 98-99; review 100
  21 Jun-27 Jun (5 weekdays): notes 101-102; review 103
  28 Jun-30 Jun (3 weekdays): notes 104; review 105
July 2027: monthly spread 106-107, 22 weekdays, 9 notes pages
  01 Jul-04 Jul (2 weekdays): notes 108; review 109
  05 Jul-11 Jul (5 weekdays): notes 110-111; review 112
  12 Jul-18 Jul (5 weekdays): notes 113-114; review 115
  19 Jul-25 Jul (5 weekdays): notes 116-117; review 118
  26 Jul-31 Jul (5 weekdays): notes 119-120; review 121
August 2027: monthly spread 122-123, 22 weekdays, 9 notes pages
  02 Aug-08 Aug (5 weekdays): notes 124-125; review 126
  09 Aug-15 Aug (5 weekdays): notes 127-128; review 129
  16 Aug-22 Aug (5 weekdays): notes 130-131; review 132
  23 Aug-29 Aug (5 weekdays): notes 133-134; review 135
  30 Aug-31 Aug (2 weekdays): notes 136; review 137
September 2027: monthly spread 138-139, 22 weekdays, 9 notes pages
  01 Sep-05 Sep (3 weekdays): notes 140; review 141
  06 Sep-12 Sep (5 weekdays): notes 142-143; review 144
  13 Sep-19 Sep (5 weekdays): notes 145-146; review 147
  20 Sep-26 Sep (5 weekdays): notes 148-149; review 150
  27 Sep-30 Sep (4 weekdays): notes 151-152; review 153
October 2027: monthly spread 154-155, 21 weekdays, 9 notes pages
  01 Oct-03 Oct (1 weekdays): notes 156; review 157
  04 Oct-10 Oct (5 weekdays): notes 158-159; review 160
  11 Oct-17 Oct (5 weekdays): notes 161-162; review 163
  18 Oct-24 Oct (5 weekdays): notes 164-165; review 166
  25 Oct-31 Oct (5 weekdays): notes 167-168; review 169
November 2027: monthly spread 170-171, 22 weekdays, 9 notes pages
  01 Nov-07 Nov (5 weekdays): notes 172-173; review 174
  08 Nov-14 Nov (5 weekdays): notes 175-176; review 177
  15 Nov-21 Nov (5 weekdays): notes 178-179; review 180
  22 Nov-28 Nov (5 weekdays): notes 181-182; review 183
  29 Nov-30 Nov (2 weekdays): notes 184; review 185
December 2027: monthly spread 186-187, 23 weekdays, 9 notes pages
  01 Dec-05 Dec (3 weekdays): notes 188; review 189
  06 Dec-12 Dec (5 weekdays): notes 190-191; review 192
  13 Dec-19 Dec (5 weekdays): notes 193-194; review 195
  20 Dec-26 Dec (5 weekdays): notes 196-197; review 198
  27 Dec-31 Dec (5 weekdays): notes 199-200; review 201

Unused pages: 202-206
Public holidays and leave are not excluded.

```
