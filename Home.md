At first you need to download stockfish or other uci engine.
Then init chessy instance with a path to executable file.

`const test = chessy('/home/yspb/Downloads/stockfish_15_x64')`

`test.analyze({ `<br>
  `fen: 'rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1',`<br>
  `multi: 3,`<br>
  `depth: 15,`<br>
  `callback: console.log`<br>
`})`

***
fen = Forsyth–Edwards notation<br>
multi = how many lines to show<br>
depth = maximum search depth<br>
callback = function that process results<br>
***


You can call analyze function again with a different fen while the process is not over.








