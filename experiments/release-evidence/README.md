# Frozen source data

These are the original evaluation rows from Experiments 039 and 041, compressed with gzip. The library path has been made repository-relative. No outcomes, input checks, ordering, timings or version identifiers have changed. The manifest identifies the original files and the compressed copies by SHA-256.

- The two final comparison sets contain 2,000 games apiece. The earlier 30 Hz comparison is retained because 041's original table includes both 30 Hz agents.
- The 1,000 held-out d3v18 games contain final hashes but no controller inputs. Use Experiment 012's seed order when selecting a prefix for verification. Rows in the file are in worker completion order.
- The Arena subset comes from [Block Stack Arena](https://github.com/HarmonChew/block-stack-web/tree/3e646dbc78be9e8b7133541a87ae4d198e6f4680/public/bots). The index retains the two relevant lists of 100 recordings. The three selected input streams are unchanged. Block Stack revision 4d46782 powers every replay.

Run `python scripts/build_whitepaper_data.py` in the research environment. The default path uses only tracked inputs. To compare against the Arena checkout, pass `--arena ../block-stack-arena`. Verify the games with `node docs/static/js/check-games.mjs`.
