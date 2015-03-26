```ruby
@players: Array of Player objects
@board: nest Array
initialize(player1=nil, player2=nil)
set_piece(Square, Piece): place pieces on board
out_of_bounds?(Square)
empty?(Square)
get_square_content(Square): return nil if empty; return Piece if not empty
```