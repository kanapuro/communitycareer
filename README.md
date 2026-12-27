# Community Career for The Sims 4

Community Member gives a Sim a job with a one-hour shift every day from 1 to 2 p.m. The base rate is 500 simoleons an hour. I made it for Sims who kept getting assigned jobs even with career progression frozen.

## History

| Milestone | Date |
| --- | --- |
| Community Career 1.2 released | February 16, 2025 |
| Last recorded support | February 16, 2025 |
| Source archive rebuilt | December 27, 2026 |

My original mod list marks 1.2 as new that day. The release falls in [The Sims 4 patch series 1.112](https://forums.ea.com/discussions/the-sims-4-mods-and-custom-content-en/re-broken-and-updated-sims-4-mods-and-cc-1-112-jan-14-2025-game-update/9357397). I didn't record the exact game build or a later compatibility check.

## Build and install

Run `python build.py` with Python 3.10 or later. The script uses only the standard library. It writes `build/kanapuro_communitycareer_1.2.package`. Install one copy in your Mods folder and enable custom content. Test on a separate save.

## Editing

- Start with `resources/CareerLevel.xml` for pay and scheduling. The career, track, interaction, reward and statistic each have their own XML file.
- Edit `resources/strings.json` for the four display strings. All 18 language tables in the original share the same English text.
- Keep the resource IDs in `index.json` stable. The four SimData files are the original binary resources. Edits to paired tuning may require corresponding SimData changes in Sims 4 Studio.

This is a reconstruction from the released package. The original editor project is unavailable. All 28 resource keys and decompressed payloads matched the original after rebuilding. Compression can change the package's file hash.

Created by kanapuro. Please ask before reposting and keep the author credit.
