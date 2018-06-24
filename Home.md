Welcome to the Lotto wiki!
***

### ILotto
ILotto defines what will always be expected from an instance of a Lotto type

### LottoGame
LottoGame is the base abstract type of all Lotto game types
LottoGame implements ILotto interface and its defined methods
The LottoGame abstract type declares CaptureDraw and allows overriding of the GetDivision logic

### Lotto
The Lotto type implements LottoGame thus also implementing ILotto
and allowing for interface segregration
Or determining a concrete type via dependency Injection

### GameFactory
GameFactory produces a concrete implementation of a LottoGame
Accepts a GameType and a draw date
Uses GameType to determine which implementation of LottoGame to instantiate

### DivisionResult
DivisionResult provides a list of division constant messages

### GameType
GameType provide a list of constant GameType descriptions