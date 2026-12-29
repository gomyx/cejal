# cejal examples

Worked examples for cejal: each one shows a small input with a dnssec count problem and the exact report it produces.

## Example 1

```
$ cejal sample1.txt
cejal: record 1: ok (dnssec count)
```

Exit status: 0.

## Example 2

```
$ cejal sample2.txt
cejal: record 2: fix (dnssec count)
```

Exit status: 1.

## Example 3

```
$ cejal sample3.txt
cejal: record 3: ok (dnssec count)
```

Exit status: 0.

