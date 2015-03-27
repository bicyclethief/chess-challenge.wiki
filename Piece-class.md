abstract superclass for Rook, Knight, Bishop, Queen, King, Pawn classes

```ruby
COLOR_WHITE = 1
COLOR_BLACK = 0
@color
legal_moves(Square, Board): returns Array of Squares of legal moves
to_s
moved? : return true if piece has made a move,
         return false if piece has not made a move
set_moved: piece has made a move
opponent?(Piece): returns true if Piece is different color as self;
                  returns false if Piece is same color
```