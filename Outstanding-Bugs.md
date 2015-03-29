## Knight crashing: FIXED
How to replicate:
```
1. g1
```

## Bishop legal moves incorrect ("moves for white bishop f1: e2, d3, c4, b5, a6, h7"): FIXED
How to replicate:
```
1. e2-e4 e7-e5
2. f1
```

## Queen crash
How to replicate:
1. e2-e4 c7-c5
2. e1-e2 d8

## King legal moves incorrect ("moves for white king e2: e3, e1"): FIXED
How to replicate:
```
1. e2-e4 e7-e5
2. e1-e2 e8-e7
3. e2
```

## Pawn legal moves does not include capture
How to replicate:
```
1. e2-e4 f7-f5
2. e1-e2 f5