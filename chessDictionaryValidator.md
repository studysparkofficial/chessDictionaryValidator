Chess Dictionary Validator
  Write a function named isValidChessBoard() that takes a dictionary argu-
  ment and returns True or False depending on if the board is valid.
  A valid board will have exactly one black king and exactly one white
  king. Each player can only have at most 16 pieces, at most 8 pawns, and
  all pieces must be on a valid space from '1a' to '8h'; that is, a piece can’t
  be on space '9z'. The piece names begin with either a 'w' or 'b' to repre-
  sent white or black, followed by 'pawn', 'knight', 'bishop', 'rook', 'queen', or
  'king'. This function should detect when a bug has resulted in an improper
  chess board.

-----------------------------><-----------------------><---------------------------><-------------------------------------------------

def isValidChessBoard(dic):

    countdic = {
        'wking':0, 'bking':0,
        'wqueen':0, 'bqueen':0,
        'wbishop':0, 'bbishop':0,
        'wpawn':0, 'bpawn':0,
        'wknight':0, 'bknight':0,
        'wrook':0, 'brook':0
    }

    white = 0
    black = 0

    for key, value in dic.items():
        if len(key) != 2:
            return False
        if key[0] not in '12345678':
            return False
        if key[1] not in 'abcdefgh':
            return False
        if value not in countdic:
            return False
        countdic[value] += 1
        if value[0] == 'w':
            white += 1
        else:
            black += 1
    if countdic['wking'] != 1 or countdic['bking'] != 1:
        return False
    if countdic['wpawn'] > 8 or countdic['bpawn'] > 8:
        return False
    if white > 16 or black > 16:
        return False
    return True

board = {
    '1h': 'bking',
    '6c': 'wqueen',
    '2g': 'bbishop',
    '5h': 'bqueen',
    '3e': 'wking'
}

print(isValidChessBoard(board))
