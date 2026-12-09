# Test Results

Run locally on Node v24.22.1 from the package directory.

## Command

```sh
rm -rf /tmp/out-noodle && MAKEFUN_OUTPUT_DIR=/tmp/out-noodle node main.ts
wc -c /tmp/out-noodle/entry.txt entry.txt .makefun/owner.json
cmp /tmp/out-noodle/entry.txt entry.txt
sha256sum /tmp/out-noodle/entry.txt entry.txt
```

## Output

```text
Slowly whisk 2 tbsp hot noodle water into one egg yolk and half the seasoning, then toss your drained noodles in it off the heat until every curl glistens in savory, golden silk.
characters: 178 / 180
written: /tmp/out-noodle/entry.txt
exit:0
178 /tmp/out-noodle/entry.txt
178 entry.txt
 58 .makefun/owner.json
cmp: identical
eb5aadebb91cac10fdd72fe685049a39fb3eadad75cd5e337f1e58bb1a14bb67  /tmp/out-noodle/entry.txt
eb5aadebb91cac10fdd72fe685049a39fb3eadad75cd5e337f1e58bb1a14bb67  entry.txt
```

## Checks

- [x] Exit code 0
- [x] Entry is 178 characters / 178 bytes (limit 1–180), single sentence, no trailing newline
- [x] Generated `/tmp/out-noodle/entry.txt` is byte-identical to committed `entry.txt` (`cmp` clean, matching sha256 `eb5aadebb91cac10fdd72fe685049a39fb3eadad75cd5e337f1e58bb1a14bb67`)
- [x] `.makefun/owner.json` is exactly 58 bytes
- [x] Program read-back verification passed (it would exit non-zero on any mismatch)
