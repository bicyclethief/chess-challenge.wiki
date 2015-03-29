Lucian has transferred the below notes & some implementation into the class:

```ruby
@players: Hash { :player1 => Player object, :player2 => Player object }
@board: Board object
initialize(args)
set_all_pieces: creates and places pieces on board in the starting position
player_turn(Player):
  # loop until valid user input
  #   user inputs a Square (of piece to move)
  #   piece_to_move = @board.get_piece_to_move(Square, Player): return nil (if empty square or opponent's piece), return Piece
  #   break if ! piece_to_move.nil?
  # end loop
  # valid_moves = piece_to_move.valid_moves
play:
```