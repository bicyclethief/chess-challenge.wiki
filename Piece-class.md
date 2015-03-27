abstract superclass for Rook, Knight, Bishop, Queen, King, Pawn classes

```ruby
@color: 
legal_moves(Square, Board): returns Array of Squares of legal moves
to_s
opponent?(Piece): returns true if Piece is different color as self;
                  returns false if Piece is same color