```ruby
LETTER_INDEX = { 'a' => 0, 'b' => 1, 'c' => 2, 'd' => 3, 'e' => 4, 'f' => 5, 'g' => 6, 'h' => 7 }
LETTERS = ('a'..'h').to_a

RANK_TO_INDEX = { 8 => 0, 7 => 1, 6 => 2, 5 => 3, 4 => 4, 3 => 5, 2 => 6, 1 => 7 }
INDEX_TO_RANK = [8, 7, 6, 5, 4, 3, 2, 1]

self.to_chess_notation(Coordinate): returns Square object
self.to_grid_notation(Square): returns Coordinate object
```

