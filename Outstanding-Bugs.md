## User Input Doesn't Accept Capital Letters (FIXED)
Need to run .downcase on user inputs of squares

## Knight crashing (FIXED)
How to replicate:
```
1. g1
```

## Bishop legal moves incorrect (FIXED)
How to replicate:
```
1. e2-e4 e7-e5
2. f1
```

## Queen crash (FIXED by Lucian -- see Queen, Rook, Bishop, and Piece for DRY refactoring. Queen now passes RSPEC. Vinh -- do you want to use Piece's new cross_checker & diagonal_checker on King?)
How to replicate:
1. e2-e4 c7-c5
2. e1-e2 d8

## King legal moves incorrect (FIXED)
How to replicate:
```
1. e2-e4 e7-e5
2. e1-e2 e8-e7
3. e2
```

## Pawn legal moves do not include capture (FIXED)
How to replicate:
```
1. e2-e4 f7-f5
2. e1-e2 f5