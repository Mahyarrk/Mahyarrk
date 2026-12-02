# Mahyar Mirzazadeh, MD

Medical doctor and self-taught programmer. My clinical background is general practice
and sleep medicine; my MD thesis (Qazvin University of Medical Sciences, 2023) compared
obstructive sleep apnea severity between REM and non-REM sleep.

Most of the work here is about one problem: research papers are trusted far more than
they are verified. I rebuild clinical analyses from raw data and write tools that check
published numbers automatically.

The rest of it comes from the same place, honestly. I run a handful of machines at home
and got tired of not knowing what was broken, so I built the dashboard that tells me.

## Repositories

### [osa-psg](https://github.com/Mahyarrk/osa-psg)
Reanalysis of my own thesis dataset in Python. All 99 published descriptive
statistics reproduce from the raw polysomnography records; two table errors in the
original SPSS output did not. On top of the audit I built a classifier comparison:
full sleep-lab signals vs. the signals a consumer smartwatch can actually measure,
for OSA severity screening. (Python, scikit-learn, AGPL-3.0)

### [project-veritas](https://github.com/Mahyarrk/project-veritas)
A statistics auditor for scientific papers. It extracts every reported number from
a manuscript, recomputes each one from the raw data with pandas, and shows the exact
calculation behind every match or mismatch. Validated against my thesis, whose two
known errors it caught. (Python, Streamlit, AGPL-3.0)

### [observer-frog](https://github.com/Mahyarrk/observer-frog)
A status dashboard for the machines you own. One static binary with no runtime, about
8 MB resident, that watches whatever services you list and keeps 30 days of uptime. The
same binary is both the collector and the reporter, so the role is a setting rather than
a separate install. It serves an installable web app, and once that is on your phone it
sends a notification while the app is closed, which is the one thing a dashboard you have
to open cannot do. Written in Rust rather than Python because it has to be handed to other
people: 4 MB against 48 MB for a single-file Python executable that antivirus flags.
(Rust, MIT)

## Stack
Python, pandas, scikit-learn, scipy, Streamlit, Rust, SQLite, Git, uv

## Contact
- LinkedIn: [linkedin.com/in/mahyar-mirzazadeh-550b3b166](https://www.linkedin.com/in/mahyar-mirzazadeh-550b3b166)
- Email: mahyarmirz@gmail.com
