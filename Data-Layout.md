Sure, here is a more descriptive and formatted version of the document, suitable for a GitHub repository:

---

# Grapheus Data Layout Documentation

This document details the data layout used by Grapheus, including the structure of the header and position data, as well as the necessary encodings. Grapheus uses a binary format (`.fin`) for its datasets. Tools to convert text files to this binary format can be found [here](https://github.com/Luecx/fin-tool/blob/main/src/main.cpp).

## Table of Contents

1. [Header](#header)
2. [Position Data](#position-data)
3. [Encodings](#encodings)
    - [Pieces](#pieces)
    - [Active Player](#active-player)
    - [Castling](#castling)
    - [Game Result](#game-result)

## Header

The data layout consists of a header followed by 32 bytes of data. The header contains:

```cpp
uint64_t position_count;
char engine_1[128];
char engine_2[128];
char comments[1024];
```

- `position_count` (8 bytes): This is required and must correspond to the size of the dataset. If not, Grapheus will consider the file corrupt.
- `engine_1` (128 bytes): Legacy field for documentation purposes.
- `engine_2` (128 bytes): Legacy field for documentation purposes.
- `comments` (1024 bytes): Legacy field for documentation purposes.

The total size of the header is 1288 bytes.

## Position Data

Following the header, there are `position_count` entries. Each position occupies 32 bytes and is structured as follows:

```cpp
// Position.m_pieces
bytes: 16, bits: 128
32 times 4 pieces. See the Pieces encoding below.

// Position.m_occupancy
bytes: 8, bits: 64
Bit board for piece location. The first entry in the above list corresponds to the LSB in the bit board.

// Position.m_meta
bytes: 1, bits: 8
Move-count (uint8_t).

bytes: 1, bits: 8
Fifty-move rule (uint8_t).

bytes: 1, bits: 8
Castling rights and active player. The MSB contains the active player. See the encoding below. The 4 LSB contain the castling rights.

bytes: 1, bits: 8
En-passant square (uint8_t).

// Position.m_result
bytes: 2, bits: 16
Score (int16_t).

bytes: 1, bits: 8
WDL (int8_t). See the encoding below.
```

## Encodings

### Pieces

```cpp
enum Pieces {
  NO_PIECE     = -1,
  WHITE_PAWN   = 0,
  WHITE_KNIGHT = 1,
  WHITE_BISHOP = 2,
  WHITE_ROOK   = 3,
  WHITE_QUEEN  = 4,
  WHITE_KING   = 5,
  BLACK_PAWN   = 8,
  BLACK_KNIGHT = 9,
  BLACK_BISHOP = 10,
  BLACK_ROOK   = 11,
  BLACK_QUEEN  = 12,
  BLACK_KING   = 13,
  N_PIECES     = 14
};
```

### Active Player

```cpp
WHITE = 0
BLACK = 1
```

### Castling

```cpp
KING_SIDE = 0
QUEEN_SIDE = 1
```

#### White Castling Rights

```cpp
WHITE_KING_SIDE = 0
WHITE_QUEEN_SIDE = 1
```

#### Black Castling Rights

```cpp
BLACK_KING_SIDE = 2
BLACK_QUEEN_SIDE = 3
```

### Game Result

```cpp
enum GameResult {
  WIN  = 1,
  DRAW = 0,
  LOSS = -1
};
```

---