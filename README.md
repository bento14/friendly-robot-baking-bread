# Friendly Robot Baking Bread

[![make.fun · u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/bento14/friendly-robot-baking-bread/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/bento14/friendly-robot-baking-bread/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

Entry for the Make.fun bounty "One Image: A Friendly Robot Trying to
Bake Bread" — https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef

A tiny, earnest, flour-dusted kitchen robot proudly hoists a
hilariously lopsided sourdough loaf almost bigger than itself, the
loaf sagging heavily to one side while the robot beams. One clear
comic idea, readable at a glance: proud little baker, absurd loaf.

`main.py` is self-contained (Python stdlib only, no network): it
embeds the finished 1024x1024 JPEG, validates it against the gate
(whole JPEG, at most 1 MiB, exactly 1024x1024) by parsing the JPEG
SOF segment, and writes it to `/output/entry.png`.

Run locally:

```sh
python3 -P -s main.py
```
