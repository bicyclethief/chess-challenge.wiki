```ruby
@players: array
@board: Board object
initialize(args) (@players, @board, @view, @moves)
play: plays the game, alternating between players, until checkmate / stalemate
get_opponent?(player): returns true if the piece is the opponents
place_pieces: creates and places pieces on board in the starting position
player_turn(player, opponent): loops through an iteration of a player's turn, incorporates pawn promotion 
players_own_piece?(player, piece): returns true if the piece's color matches the given piece color
in_legal_moves?(destination_square, legal_moves): returns true if a given square is a legal move
```