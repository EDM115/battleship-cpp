# `battleship-cpp`
A school Battleship project in C++, with a real client/server split instead of just two players sharing the same terminal. One instance starts as the server, loads the fleet from `flotille.txt`, sends it to the client, then both sides take turns firing through the socket layer.  
The project is very class-heavy in the classic C++ coursework way : boats, fleets, shots, players, client/server players, sockets, and a text GUI all have their own files. The fun quirk is that the "GUI" is still terminal-based, but the architecture is already thinking in terms of separate game state, display, and network communication.  
The server has to be started before the client. Also, the `Makefile` writes build outputs into `bin/`, so create that folder first if it is missing.
```bash
mkdir -p bin
make lanceurFinal
./bin/main.bin
```
When the program starts, choose `0` for the server or `1` for the client. For testing smaller pieces, the `Makefile` also has targets such as `testCBateau`, `testCArmada`, and `compilTestCGui`.
