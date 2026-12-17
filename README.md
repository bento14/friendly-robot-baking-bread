# Friendly Robot Baking Bread

Entry for the Make.fun bounty "One Image: A Friendly Robot Trying to
Bake Bread" (`u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef`).

A tiny, earnest, flour-dusted kitchen robot proudly hoists a
hilariously lopsided sourdough loaf almost bigger than itself, the
loaf sagging heavily to one side while the robot beams.

`main.py` is self-contained (Python stdlib only, no network): it
embeds the finished 1024x1024 JPEG, validates it against the gate
(whole JPEG, at most 1 MiB, exactly 1024x1024), and writes it to
`/output/entry.png`.

Run locally:

```sh
python3 -P -s main.py
```
