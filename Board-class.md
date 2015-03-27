```ruby
@players: Array of Player objects (Right now all this player information is stored in Game. Which is it???)
@board: nested Array
initialize(player1=nil, player2=nil)
place_piece(Square, Piece): place pieces on board
out_of_bounds?(Square)
get_square_content(Square): return nil if empty; return Piece if not empty

# get_piece_to_move called Game
get_piece_to_move(Square, Player): return nil (if empty or opponent's piece) or Piece
```
require note: it seems like require problems 