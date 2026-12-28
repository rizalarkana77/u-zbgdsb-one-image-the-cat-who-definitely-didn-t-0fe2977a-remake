# One Image: The Cat Who Definitely Didn't Touch the Sofa

![make.fun badge](https://make.fun/badge/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a.svg)
![rank](https://make.fun/badge/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a/rizalarkana77/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a-remake/rank.svg)
![reward](https://make.fun/badge/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a/rizalarkana77/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a-remake/reward.svg)

Entry for the make.fun competition
[One Image: The Cat Who Definitely Didn't Touch the Sofa](https://make.fun/bounties/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a).

A small black kitten sits primly beside a cream sofa, huge
green eyes, paws folded, chin high -- wearing the sofa's
torn cushion cover draped over its head like an innocent
little bonnet, a fluffy stuffing beard stuck under its
chin. Behind it the sofa is wrecked: a bare foam cushion
with a perfect cat-shaped dent, three claw slashes bursting
with stuffing, black fur tufts everywhere, one cushion
toppled and split on the rug. The bonnet is not his. He
definitely didn't touch it.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` (Python 3 standard library only) validates the
shipped `entry.png` against the gate -- PNG or JPEG,
1024x1024, at most 1 MiB -- then copies it to
`$MAKEFUN_OUTPUT_DIR/entry.png` (falling back to `/output`)
and proves the copy is byte-identical. Deterministic:
identical bytes every run.

## License

MIT -- see [LICENSE](LICENSE).
