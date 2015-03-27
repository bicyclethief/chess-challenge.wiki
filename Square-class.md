maps to the real world chess board square notation
```ruby
@column:             String referring the column (e.g. a, b, c, d, ..., h)
@row:                integer referring to the row (1-8)
add_row(integer):    change to the adjacent Square up (positive param) or down (negative param)
add_column(integer): change to the adjacent Square right (positive param) or left (negative param)
equal?(Square):      return true if Square's column and row are the same as the self Square;
                     return false if either Square's column or row are different as the self Square
```