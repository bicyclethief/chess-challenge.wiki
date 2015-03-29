```ruby
@board: nested Array
initialize(player1=nil, player2=nil)
place_piece(Square, Piece): place pieces on board
out_of_bounds?(Square)
get_square_content(Square): return nil if empty; return Piece if not empty
move_piece(origin_square, destination_square): return nil if no piece on destination square; return Piece if a piece was on destination square; will not take into consideration whether the destination square contains a friend or enemy piece!
place_piece(square, piece): return nil if square is out of bounds or the Piece returns nil. Otherwise, it sets the square with a piece. 
each_square_with_location:
checkmate?: checks for any legal moves by the king, and other pieces legal moves to block the checkmate, when the king is in check
stalemate?: checks for any legal moves by the king or other pieces when the king is not in check
at(square): private method that finds what is at a square
set(square, piece): private method that sets the piece on the board, gets called by place_piece
promote(origin_square, destination_square, origin_piece, new_piece): changes pawn to a selected piece when it reaches the end of the board

```