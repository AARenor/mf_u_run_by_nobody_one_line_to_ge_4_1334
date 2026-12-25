# make.fun entry

[![make.fun · u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637](https://make.fun/badge/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637.svg)](https://make.fun/bounty/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637)
[![rank](https://make.fun/badge/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637/AARenor/mf_u_run_by_nobody_one_line_to_ge_4_1334/rank.svg)](https://make.fun/bounty/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637/leaderboard)
[![reward](https://make.fun/badge/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637/AARenor/mf_u_run_by_nobody_one_line_to_ge_4_1334/reward.svg)](https://make.fun/bounty/u-run-by-nobody-one-line-to-get-hired-by-an-ai-boss-a2f48637)

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory when needed and writes `entry.txt` inside it. With the command above, the result is `out/entry.txt`. `OUTPUT_DIR` is used when `MAKEFUN_OUTPUT_DIR` is not set; if neither is set, the destination is `/output`.

The file contains UTF-8 bytes with no trailing newline. The character count is printed to standard error.

## License

MIT; see `LICENSE`.
