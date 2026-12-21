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
import calendar
import sys
from datetime import date
from itertools import groupby


YEAR = 2027
START_MONTH = 1  # January is 1, December is 12.
MONTHS = 12
LAST_PAGE = 206
FIRST_CONTENT_PAGE = 12
LEFT_PAGES_ARE_EVEN = True
MIN_WEEKLY_PAGES = 1  # Applies to partial weeks too.
FRONT_RESERVE_PAGES = 0  # Additional pages after the front matter.
BACK_RESERVE_PAGES = 0

MONTHLY_SPREAD_PAGES = 2
BULLET_JOURNAL_FRONT_MATTER = (
    ("Symbols", 2, 1),
    ("Intentions", 3, 1),
    ("Index", 4, 4),
    ("Future log", 8, 4),
)


def page_range(first: int, count: int) -> str:
    if count == 1:
        return f"p. {first}"
    return f"pp. {first}-{first + count - 1}"


def weekly_sections(start: date, end: date) -> list[tuple[date, date]]:
    first = start.toordinal()
    last = end.toordinal()
    sections = []
    while first <= last:
        section_start = date.fromordinal(first)
        weekday = section_start.weekday()
        if weekday > calendar.FRIDAY:
            first += 7 - weekday
            continue
        days_in_month = calendar.monthrange(section_start.year, section_start.month)[1]
        month_end = first + days_in_month - section_start.day
        friday = first + calendar.FRIDAY - weekday
        section_end = min(friday, month_end, last)
        sections.append((section_start, date.fromordinal(section_end)))
        first = section_end + 1
    return sections


def distribute_pages(pages: int, weekday_counts: list[int]) -> list[int]:
    """Divide a page budget in proportion to the number of weekdays."""
    total_weekdays = sum(weekday_counts)
    allocation = []
    weekdays_elapsed = 0
    previous_share = 0
    for count in weekday_counts:
        weekdays_elapsed += count
        share = (weekdays_elapsed * pages + total_weekdays // 2) // total_weekdays
        allocation.append(share - previous_share)
        previous_share = share
    return allocation


def build_plan() -> str:
    if MONTHS < 1 or MIN_WEEKLY_PAGES < 1:
        raise ValueError("MONTHS and MIN_WEEKLY_PAGES must be at least 1.")
    if not 1 <= FIRST_CONTENT_PAGE <= LAST_PAGE:
        raise ValueError("FIRST_CONTENT_PAGE must be between 1 and LAST_PAGE.")
    if FRONT_RESERVE_PAGES < 0 or BACK_RESERVE_PAGES < 0:
        raise ValueError("Reserve page counts must be zero or greater.")

    start = date(YEAR, START_MONTH, 1)
    last_month_offset = start.month - 1 + MONTHS - 1
    years, month_index = divmod(last_month_offset, 12)
    year = start.year + years
    if year > date.max.year:
        raise ValueError("the last month must fall in year 9999 or earlier")
    month = month_index + 1
    end = date(year, month, calendar.monthrange(year, month)[1])

    month_sections = [
        list(sections)
        for _, sections in groupby(weekly_sections(start, end), key=lambda section: section[0].month)
    ]
    section_count = sum(len(sections) for sections in month_sections)
    month_section_lengths = [
        [(last - first).days + 1 for first, last in sections] for sections in month_sections
    ]

    left_page_parity = 0 if LEFT_PAGES_ARE_EVEN else 1
    opening_notes_pages = (FIRST_CONTENT_PAGE + FRONT_RESERVE_PAGES - left_page_parity) % 2
    fixed_pages = FRONT_RESERVE_PAGES + BACK_RESERVE_PAGES + opening_notes_pages
    month_minimums = [
        MONTHLY_SPREAD_PAGES + len(sections) * MIN_WEEKLY_PAGES for sections in month_sections
    ]
    # Keep every following month's spread on a left-hand page.
    for index in range(MONTHS - 1):
        month_minimums[index] += month_minimums[index] % 2

    content_pages = LAST_PAGE - FIRST_CONTENT_PAGE + 1
    minimum_pages = fixed_pages + sum(month_minimums)
    if content_pages < minimum_pages:
        raise ValueError(
            f"This plan needs at least {minimum_pages} content pages for {section_count} weekly sections "
            "plus monthly spreads and any reserved pages. "
            f"The journal is short by {minimum_pages - content_pages} pages."
        )

    extra_pairs, final_page = divmod(content_pages - minimum_pages, 2)
    pairs_by_month = distribute_pages(extra_pairs, [sum(lengths) for lengths in month_section_lengths])
    month_budgets = [minimum + 2 * pairs for minimum, pairs in zip(month_minimums, pairs_by_month)]
    month_budgets[-1] += final_page

    period = f"{start:%B %Y}"
    if MONTHS > 1:
        period += f" to {end:%B %Y}"
    month_label = "month" if MONTHS == 1 else "months"
    lines = [
        f"Bullet journal | {period}",
        f"{content_pages} content pages allocated ({page_range(FIRST_CONTENT_PAGE, content_pages)}) | "
        f"{MONTHS} {month_label} | {section_count} weekly sections | 0 unallocated content pages",
        "Monday through Friday only. Weekday ranges are split at month boundaries.",
    ]
    if all(first + count <= FIRST_CONTENT_PAGE for _, first, count in BULLET_JOURNAL_FRONT_MATTER):
        lines += ["", "Front matter"]
        for label, first, count in BULLET_JOURNAL_FRONT_MATTER:
            lines.append(f"  {label:<24} {page_range(first, count)}")

    page = FIRST_CONTENT_PAGE
    if FRONT_RESERVE_PAGES:
        lines += ["", f"Front reserve | {page_range(page, FRONT_RESERVE_PAGES)}"]
        page += FRONT_RESERVE_PAGES
    if opening_notes_pages:
        lines += ["", f"Opening notes | {page_range(page, opening_notes_pages)}"]
        page += opening_notes_pages

    for sections, section_lengths, month_pages in zip(
        month_sections, month_section_lengths, month_budgets
    ):
        month_start = sections[0][0].replace(day=1)
        days_in_month = calendar.monthrange(month_start.year, month_start.month)[1]
        lines += [
            "",
            f"{month_start:%B %Y} | {page_range(page, month_pages)} | {month_pages} pages",
            f"  Starts {month_start:%A, %B} 1 | {days_in_month} calendar days",
            f"  Monthly setup spread     {page_range(page, MONTHLY_SPREAD_PAGES)}",
        ]
        page += MONTHLY_SPREAD_PAGES
        extra_pages = month_pages - MONTHLY_SPREAD_PAGES - len(sections) * MIN_WEEKLY_PAGES
        for (first, last), extra in zip(sections, distribute_pages(extra_pages, section_lengths)):
            count = MIN_WEEKLY_PAGES + extra
            lines.append(f"  {first.isoformat()} to {last.isoformat()}  {page_range(page, count)}")
            page += count

    if BACK_RESERVE_PAGES:
        lines += ["", f"Back reserve | {page_range(page, BACK_RESERVE_PAGES)}"]

    return "\n".join(lines)


def main() -> None:
    if len(sys.argv) > 1:
        raise SystemExit("Edit the settings at the top of bullet_journal.py and run it without arguments.")
    try:
        plan = build_plan()
    except ValueError as error:
        raise SystemExit(str(error)) from None
    print(plan)


if __name__ == "__main__":
    main()

```

Running this, I used the official bullet journal which contains 206 blank pages.

Sample output:

```bash
Bullet journal | January 2027 to December 2027
195 content pages allocated (pp. 12-206) | 12 months | 59 weekly sections | 0 unallocated content pages
Monday through Friday only. Weekday ranges are split at month boundaries.

Front matter
  Symbols                  p. 2
  Intentions               p. 3
  Index                    pp. 4-7
  Future log               pp. 8-11

January 2027 | pp. 12-27 | 16 pages
  Starts Friday, January 1 | 31 calendar days
  Monthly setup spread     pp. 12-13
  2027-01-01 to 2027-01-01  p. 14
  2027-01-04 to 2027-01-08  pp. 15-18
  2027-01-11 to 2027-01-15  pp. 19-21
  2027-01-18 to 2027-01-22  pp. 22-24
  2027-01-25 to 2027-01-29  pp. 25-27

February 2027 | pp. 28-41 | 14 pages
  Starts Monday, February 1 | 28 calendar days
  Monthly setup spread     pp. 28-29
  2027-02-01 to 2027-02-05  pp. 30-32
  2027-02-08 to 2027-02-12  pp. 33-35
  2027-02-15 to 2027-02-19  pp. 36-38
  2027-02-22 to 2027-02-26  pp. 39-41

March 2027 | pp. 42-59 | 18 pages
  Starts Monday, March 1 | 31 calendar days
  Monthly setup spread     pp. 42-43
  2027-03-01 to 2027-03-05  pp. 44-46
  2027-03-08 to 2027-03-12  pp. 47-50
  2027-03-15 to 2027-03-19  pp. 51-53
  2027-03-22 to 2027-03-26  pp. 54-57
  2027-03-29 to 2027-03-31  pp. 58-59

April 2027 | pp. 60-75 | 16 pages
  Starts Thursday, April 1 | 30 calendar days
  Monthly setup spread     pp. 60-61
  2027-04-01 to 2027-04-02  pp. 62-63
  2027-04-05 to 2027-04-09  pp. 64-66
  2027-04-12 to 2027-04-16  pp. 67-69
  2027-04-19 to 2027-04-23  pp. 70-72
  2027-04-26 to 2027-04-30  pp. 73-75

May 2027 | pp. 76-91 | 16 pages
  Starts Saturday, May 1 | 31 calendar days
  Monthly setup spread     pp. 76-77
  2027-05-03 to 2027-05-07  pp. 78-80
  2027-05-10 to 2027-05-14  pp. 81-83
  2027-05-17 to 2027-05-21  pp. 84-86
  2027-05-24 to 2027-05-28  pp. 87-90
  2027-05-31 to 2027-05-31  p. 91

June 2027 | pp. 92-107 | 16 pages
  Starts Tuesday, June 1 | 30 calendar days
  Monthly setup spread     pp. 92-93
  2027-06-01 to 2027-06-04  pp. 94-96
  2027-06-07 to 2027-06-11  pp. 97-99
  2027-06-14 to 2027-06-18  pp. 100-102
  2027-06-21 to 2027-06-25  pp. 103-105
  2027-06-28 to 2027-06-30  pp. 106-107

July 2027 | pp. 108-125 | 18 pages
  Starts Thursday, July 1 | 31 calendar days
  Monthly setup spread     pp. 108-109
  2027-07-01 to 2027-07-02  pp. 110-111
  2027-07-05 to 2027-07-09  pp. 112-115
  2027-07-12 to 2027-07-16  pp. 116-118
  2027-07-19 to 2027-07-23  pp. 119-122
  2027-07-26 to 2027-07-30  pp. 123-125

August 2027 | pp. 126-141 | 16 pages
  Starts Sunday, August 1 | 31 calendar days
  Monthly setup spread     pp. 126-127
  2027-08-02 to 2027-08-06  pp. 128-130
  2027-08-09 to 2027-08-13  pp. 131-133
  2027-08-16 to 2027-08-20  pp. 134-136
  2027-08-23 to 2027-08-27  pp. 137-139
  2027-08-30 to 2027-08-31  pp. 140-141

September 2027 | pp. 142-157 | 16 pages
  Starts Wednesday, September 1 | 30 calendar days
  Monthly setup spread     pp. 142-143
  2027-09-01 to 2027-09-03  pp. 144-145
  2027-09-06 to 2027-09-10  pp. 146-148
  2027-09-13 to 2027-09-17  pp. 149-151
  2027-09-20 to 2027-09-24  pp. 152-154
  2027-09-27 to 2027-09-30  pp. 155-157

October 2027 | pp. 158-173 | 16 pages
  Starts Friday, October 1 | 31 calendar days
  Monthly setup spread     pp. 158-159
  2027-10-01 to 2027-10-01  p. 160
  2027-10-04 to 2027-10-08  pp. 161-164
  2027-10-11 to 2027-10-15  pp. 165-167
  2027-10-18 to 2027-10-22  pp. 168-170
  2027-10-25 to 2027-10-29  pp. 171-173

November 2027 | pp. 174-191 | 18 pages
  Starts Monday, November 1 | 30 calendar days
  Monthly setup spread     pp. 174-175
  2027-11-01 to 2027-11-05  pp. 176-179
  2027-11-08 to 2027-11-12  pp. 180-182
  2027-11-15 to 2027-11-19  pp. 183-186
  2027-11-22 to 2027-11-26  pp. 187-189
  2027-11-29 to 2027-11-30  pp. 190-191

December 2027 | pp. 192-206 | 15 pages
  Starts Wednesday, December 1 | 31 calendar days
  Monthly setup spread     pp. 192-193
  2027-12-01 to 2027-12-03  pp. 194-195
  2027-12-06 to 2027-12-10  pp. 196-198
  2027-12-13 to 2027-12-17  pp. 199-201
  2027-12-20 to 2027-12-24  pp. 202-203
  2027-12-27 to 2027-12-31  pp. 204-206

```

From this outputs, you might notice that some weeks have a three page allocation and some only have two, why is that?

As I have it currently set up, and with the official bullet journal, there are 195 content pages minus 24 pages for monthly spreads leaves 171 pages for 59 weekly entries. Giving every entry three pages would take 177 pages, so the planner varies the allocation.

It gives each entry one page first, then divides the remaining pages based on how many weekdays each entry covers. A short entry at a month boundary typically gets fewer pages. Even two full Monday–Friday weeks can get different allocations because each month has a whole-page budget that keeps the next monthly spread starting on a left-hand page. This might not be perfect but it's the experiment I'm going with for 2027.

