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
name: downcase method for the piece names
legal_moves_delete(direction_array, board): deletes all illegal moves by checking out of bounds, opponent squares and team squares and returns an array with the only legal moves for a piece
cross_checker(square_object, board, counter_max): helper method for the pieces that checks for all the squares up, down, left, and right and puts it into an array
diagonals_checker(square_object, board, counter_max): checks for possible diagonal squares and adds them into an array
delete_friend_occupied_squares(squares, board): deletes squares that are occupied by your own team's pieces
delete_bad_squares(squares, board): deletes out of bounds squares

```