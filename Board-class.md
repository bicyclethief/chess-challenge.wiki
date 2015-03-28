```ruby
@players: Array of Player objects (Right now all this player information is stored in Game. Which is it???)
@board: nested Array
initialize(player1=nil, player2=nil)
place_piece(Square, Piece): place pieces on board
out_of_bounds?(Square)
get_square_content(Square): return nil if empty; return Piece if not empty
move_piece(origin_square, destination_square): return nil if no piece on destination square; return Piece if a piece was on destination square; will not take into consideration whether the destination square contains a friend or enemy piece!
```