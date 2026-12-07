# The FCFL Almanac

The complete history of the First Crack Fantasy League, as a website.

- `index.html` is the Almanac.
- `mcleod.html` is the Don McLeod Medal voting comparison: every season recounted under each option the league considered. The adopted rule is Top 4, shared places, from 2027.

## Updating the Almanac

1. Run the rebuild as usual: `python fcfl_rebuild_v40.py FCFLAlmanacRawData.xlsx`
2. Check Data Check in the new `FCFL_Dashboard_UPDATED.html`.
3. Rename that file to `index.html`.
4. On GitHub, open this repository, choose **Add file → Upload files**, drop `index.html` in and press **Commit changes**.

The site updates a minute or two later.
