# Mahyar Mirzazadeh, MD

Medical doctor and self-taught programmer. General practice and sleep medicine; my MD thesis (Qazvin
University of Medical Sciences, 2023) compared sleep apnea severity between REM and non-REM sleep.

Most of what I do here comes from one annoyance: research papers are trusted far more than they are
verified. I rebuild clinical analyses from raw data and write tools that check the numbers.

The rest comes from a smaller annoyance. I run services across a few machines at home and got tired of
not knowing what was broken, so I built the thing that tells me.

## Repositories

### [observer-frog](https://github.com/Mahyarrk/observer-frog)
A status dashboard that is one static binary, about 8 MB, no runtime. It watches the services you list,
keeps 30 days of uptime, and knows 23 common self-hosted things by their signatures, so adding
Syncthing is one command. Anything else you write by hand, including scheduled jobs that report in and
go stale when they stop. Head or tail is a setting rather than a second install.

It serves a web app, and installed on a phone it sends notifications while the app is closed, which is
the one thing a dashboard you have to open cannot do. `uninstall` removes what `install` created.
(Rust, MIT)

Being straight: [Uptime Kuma](https://github.com/louislam/uptime-kuma) does more and most people
should use it. This exists because I wanted one file on machines where Docker is not an option, and
because "is my Syncthing still Syncthing" is a narrower question than "does this URL answer".

### [project-veritas](https://github.com/Mahyarrk/project-veritas)
A statistics auditor for papers. It pulls every reported number out of a manuscript, recomputes each
one from the raw data, and shows the working behind every match or mismatch. Validated on my thesis,
whose two known errors it caught. (Python, Streamlit, AGPL-3.0)

### [osa-psg](https://github.com/Mahyarrk/osa-psg)
Reanalysis of my thesis dataset. All 99 published descriptive statistics reproduce from the raw
polysomnography records; two table errors in the original SPSS output did not. On top of that, a
classifier comparison: full sleep-lab signals against what a consumer smartwatch can measure, for OSA
severity screening. (Python, scikit-learn, AGPL-3.0)

## Stack

Python, pandas, scikit-learn, Streamlit, Rust, SQLite, uv

## Contact

- LinkedIn: [mahyar-mirzazadeh-550b3b166](https://www.linkedin.com/in/mahyar-mirzazadeh-550b3b166)
- Email: mahyarmirz@gmail.com
