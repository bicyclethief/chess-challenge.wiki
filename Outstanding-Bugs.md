## Pawn promotion isn't updating the view correctly & capture logic is being initiated. (FIXED)

b1-a3
h7-h5
h2-h4
g7-g5
g2-g4
h5-g4
h4-g5
g4-g3
g1-h3
g3-f2
f1-g2
f2-f1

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