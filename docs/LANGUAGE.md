# Language

moonBASIC here is this runtime's dialect. It keeps the everyday BASIC forms and this engine's commands (`Graphics3D`, `CreateCube`, `HostGame`). A walk through a whole program and the engine is [GUIDE.md](GUIDE.md). Raylib command names (`App.Open`, `Draw.Text`, `Render.*`, `Model.*`) are not registered.

Names are case-insensitive. A newline or a colon starts the next statement. `End` stops the program.

Type suffixes are optional. The forms are `Local` / `Global` / `Static`, `Type` records, `If` / `Select` / `For` / `While` / `Repeat` / `Do`, `Function` with `Return`, `As` signatures, `@Name` and anonymous functions, `Erase` / `Delete`, `For v = Each(Type)`, and coroutines.

Plain functions also answer under a topic name: `Math.Abs`, `Math.Lerp`, `String.Upper`, `List.Add`, `Map.Get`. `Input.KeyDown`, `Time.Delta`, `Entity.SetPos`, `File.Read`, `Json.Load`, `Sound.Play`, and `Net.Host` are the same commands as `KeyDown`, `DeltaTime`, `PositionEntity`, `ReadFile`, `JSONLoad`, `PlaySound`, and `HostGame`. A handle still uses `cube.SetPos(x, y, z)`.

`$` `#` `%` on a name still mean the same variable, so older Blitz-style scripts keep running.

## Comments

`;` `'` and `//` run to the end of the line. `Rem` does the same, and stops at a colon, so `Rem note : Print 1` still prints. `/* ... */` is a block comment, including across lines. `a/*b*/c` is `a` then `c`, with no space required.

`'''` at the start of a line is a doc comment. The lines immediately above a `Function` are stored on that function. A doc comment anywhere else is skipped.

## Values

- Numbers: `1`, `3.14`, hex `$FFECc8` (packed RGB integer)
- Strings: `"hello"` (`""` inside a string is one quote)
- Vec3: `[0, 2.2, -8]` — expands to `x, y, z` on Position / Scale / Rotate / wind
- `Hex("FFECc8")` / `$FFECc8` unpack to `r, g, b` on Color commands
- Color channels are **0–255**, or **0–1 if every channel is ≤ 1** (`Color(0.5, 0, 0)` is mid-red)
- Suffixes `$` `#` `%` on names are the same variable (`yaw#` and `yaw`). `#` does not change the value. `%` truncates to an integer. `$` forces a string. Prefer plain names.
- Undefined names are `0`
- `0` and `""` are false; anything else is true
- `True` / `Yes` are 1 (true). `False` / `No` / `Null` are 0 (false, empty)
- `x = Null` stores 0. Compare with `If x = Null Then`. `If Not Null` is the same as `If Not 0` (true)
- `Pi` is a builtin

## Operators

`+ - * / ^ Mod`  
`And Or Xor Not`  
`= <> < > <= >=` (`=<` `=>` `><` also lex)

`+` concatenates if either side is a string.

## Math (degrees)

Angles are **degrees** everywhere, including `Sin` / `Cos` / `Tan` / `ASin` / `ACos` / `ATan` / `ATan2`, `WrapAngle`, `AngleDelta`, `ApproachAngle`, `PointYaw` / `PointPitch`, and entity `DeltaYaw` / `DeltaPitch`. There is no radian mode.

Each function returns one number (Blitz style). Use `NormX`/`NormY` or `RotatedX`/`RotatedY` instead of a vector type.

Frame-rate independent move: `x = Approach(x, target, speed * Time.Delta())`.

Full list: [COMMANDS.md](COMMANDS.md) (Math). Demo: `examples/math.mb`.

## Statements

```basic
x = 1 : y = 2
If x > 0 Then Print "ok"
If x > 0 Then
    Print "block"
ElseIf x = 0 Then
    Print "zero"
Else
    Print "neg"
EndIf

While True
    If Input.KeyDown(KEY_ESCAPE) Then End
    Flip
Wend

For i = 1 To 10 Step 2
    Print i
Next

Repeat
    n = n + 1
Until n = 5

Select n
    Case 1
        Print "one"
    Case 2, 3
        Print "few"
    Case 4 To 9
        Print "more"
    Default
        Print "other"
End Select

Const MaxLives = 3

Data 10, 20, "ok"
Read a, b, s$
Restore

Dim scores(10)
scores(0) = 3
Print ArraySize(scores)

lst = CreateList()
ListAdd lst, 7
Print ListGet(lst, 0), ListCount(lst)

Function Double(n)
    Return n * 2
End Function

Include "lib.mb"
Import "lib.mb" As Math
End
```

## Do, Exit, Static, Enum, strings

```basic
Enum State
    IDLE
    WALK
End Enum
Print State.IDLE
Print STATE_IDLE

Print $"n={1+1}"
Print $"hp={3.5:.1f}"

x = 0
Do
    x = x + 1
    If x = 3 Then Exit Do
Loop

Function Hits()
    Static n = 0
    n = n + 1
    Return n
End Function
```

`Do` … `Loop` repeats. `Do While cond` … `Loop` tests at the top. `Do` … `Loop Until cond` and `Do` … `Loop While cond` test at the bottom. `Exit Do`, `Exit For`, `Exit While`, and `Exit Repeat` leave that kind of loop. A bare `Exit` leaves the nearest loop. `Exit Function` returns 0.

`Static n = 0` inside a function keeps `n` across calls. The first call starts at the written value. Later calls see the value left last time.

`Enum State` defines `IDLE`, `STATE_IDLE`, and a record named `State`, so `State.IDLE` is `0`. The next name is one higher unless you write `WALK = 4`.

`$"text {expr}"` builds one string. `{expr:.2f}` formats a number (`3.50`). `{name:s}` inserts text.

## Functions, instances, and coroutines

`As` on a parameter, a function result, a `Local`, a `Global`, or a `Static` accepts `Integer`, `Float`, `String`, `Bool`, or a `Type` name. `Integer` truncates. `Bool` becomes `1` or `0`. `String` stringifies. A user type must be that type, or `0`. Later assigns to that name keep the same rule.

```basic
Local hp As Integer = 3.9
hp = hp + 0.6
Print hp
```

`hp` starts at `3`. After the add it is `4`. `Local hp% = 3.9` is the same truncation, written with a suffix instead of `As`.

`@Name` is a function value. `Function()` … `End Function` with no name is an anonymous function. Call either with `f()`.

`New(Enemy)` creates an `Enemy` and remembers it. `For e = Each(Enemy)` walks those instances. `Delete e1` drops that instance and sets the variable to `0`. `Erase a` sets one array, type, map, or function variable to `0`. `Erase All` does that for every global of those kinds. It does not free entity ids.

`Dim scores(10)` is indexes `0` through `10` (Blitz). `Dim plat As Platform(4)` follows the moonBASIC count: indexes `0` through `3`. A type body can list fields as `x, y, z` or as `Field x`. `EndType`, `EndEnum`, `EndIf`, `EndFunction`, and `EndSelect` are one word or two.

`String.Interp("Hi {0}", name)` fills numbered holes. `Format(3.5, "%.1f")` and `String.Format` do the same job as `{expr:.1f}`. `Free.All` is `Erase All`. 

A `Coroutine` block starts when the program starts. `Yield` pauses it until the next `Flip`, or until the program ends. `Coroutine.Wait(seconds)` pauses for that long. `Coroutine.Start(@Fn)` starts a normal function as a coroutine and returns its id (`1` for the first coroutine, including blocks that started on their own).

```basic
Function Cut(n As Integer) As Integer
    Return n + 0.9
End Function

f = Function()
    Return 7
End Function
Print f()
Print Coroutine.Start(@Cut)

Type Enemy
    Field hp
End Type
e1 = New(Enemy)
For e = Each(Enemy)
    Print e.hp
Next
Delete e1
Erase All

Coroutine Tick
    Yield
    Print "after"
End Coroutine
```

## Struct / Type

`Struct` and `Type` are the same. Fields, a constructor, and `.field`. Methods use `Self` (or `This`, or a leading `.x`). Assignment shares the object; `Copy` makes another one.

```basic
Struct Vec
    Field x
    Field y
    Method Length()
        Return Sqr(Self.x * Self.x + Self.y * Self.y)
    End Method
End Struct

v = Vec(3, 4)
Print v.x, v.Length()
w = v
w.x = 0
Print v.x
```

`v = New Vec` is an empty instance. `End Type` / `EndStruct` / `End Method` also work.

`Method Vec.Add(n)` after the type is allowed.

Assignment shares the struct. Changing `w.x` also changes `v`. `Copy(v)` is a separate object.

Several fields can sit on one line: `Field x, y, z`.

## Arrays of types

`Dim pads(8) As Pad` makes a Blitz array (indexes `0` through `8`). Empty slots stay `0` until you write a field or store a value. `pads(i).y = 1` creates a `Pad` in that slot and sets the field. `For p In pads` and `For Each p In pads` visit slots that hold a value and skip the empty ones. Field writes on the loop variable change the array element. `Redim pads(4) As Pad` builds a new array and copies the overlapping slots. `scores(i)` and `scores[i]` are the same index. A missing index reads as `0`.

```basic
Type Pad
    Field x, y, z, w, d
End Type
Dim pads(8) As Pad
pads(1).x = 10
pads(1).y = 2
For p In pads
    Print p.x
Next
```

`CreateList()` values work with `For item In list` as well. Numbers in a `For` loop are still `For i = 1 To n`.

## Defaults, locals, and several results

Parameters can have defaults, and a default may use an earlier parameter. Inside a `Function`, a new name is local. `Global n` (with no value) keeps assigning the existing global and does not reset it. `Strict` rejects a bare assignment in a function unless the name is a parameter, a `Local`, or a `Global`.

`Return a, b` and `a, b = 1, 2` pack and unpack a list of values. One function still returns one value; that value may be a vector of several numbers.

```basic
Function Add(a, b = 10)
    Return a + b
End Function

n = 1
Function Bump()
    Global n
    n = n + 1
End Function
```

`Read coin.x, coin.y` stores DATA into fields. `coin` must already be a struct.

## Import / Namespace

`Include "file.mb"` splices the file into this program.

`Import "file.mb"` is the same. `Import "file.mb" As Math` prefixes types and functions: `Math.Double(2)`.

```basic
Namespace Util
    Function Sum(a, b)
        Return a + b
    End Function
End Namespace
Print Util.Sum(1, 2)
```

See `examples/struct.mb` and `examples/modern.mb`.

`Const name = value` is a compile-time name. `Data` / `Read` / `Restore` walk a program-wide DATA pointer.

## Strict, maps, Try, and states

`Strict` at the top of the file makes a bare name an error until it is a parameter, a `Local`, a `Global`, or a `Static`. Without `Strict`, a name that has never been written reads as `0`.

```basic
Strict
Local hp% = 3.9
Local name$ = 12
```

`hp%` is `3` (the `%` suffix truncates). `name$` is the string `"12"` (the `$` suffix stringifies). `#` marks a float and does not change the value.

`CreateMap()` returns a map. Keys are strings, compared without case. `MapSet m, "hp", 3` stores a value. `MapGet(m, "hp")` reads it, or `0` when the key is absent. `MapHas`, `MapDelete`, and `MapCount` test, remove, and count. `m("hp")` and `m("hp") = 3` are the same get and set. `Map.Get` is `MapGet`.

```basic
Local m = CreateMap()
MapSet m, "hp", 3
m("name") = "Ada"
Print MapGet(m, "hp"), m("name"), MapCount(m)
```

`Try` runs a block. A runtime error, including a failed `Assert`, jumps to `Catch`. The name after `Catch` receives the error text. `End Try` closes the block.

```basic
Try
    ReadText "missing.txt"
Catch err$
    Print err$
End Try
```

`CreateStateMachine()` returns an id. `AddState sm, "idle", "OnIdle"` records a function name; the first state added is the current one. `GoState sm, "walk"` switches. `UpdateState sm` calls the current state's function. `AddTransition sm, from$, to$, func$` runs first: a nonzero `func()` switches to `to$`. `from$` of `*` matches whatever state is current. `StateName(sm)` is that name. `Callback(OnIdle)` is a function value, the same kind of value as `@OnIdle`.

`CreateUtility()` returns an id you do not pass to `UpdateState`. `UtilityConsider u, "attack", score` stores a number. `UtilityChoose(u)` returns the name with the highest score.

```basic
Local sm = CreateStateMachine()
AddState sm, "idle", "OnIdle"
Function OnIdle()
    Print "idle"
End Function
UpdateState sm
```

## Dot methods (entity handles)

`recv.Name(` is a method. `recv.Name` without `(` is still a field (`v.x`).

`cam.Position(0, 2.2, -8)` is `Entity.SetPos(cam, 0, 2.2, -8)`. Mutating commands return the handle, so this works:

```basic
box = CreateCube().Scale(1, 1, 1).Position([0, 1, 0]).Color($FFECc8)
```

Classic `PositionEntity box, 0, 1, 0` is unchanged.

| Method | Command |
| --- | --- |
| `Position` | `SetPosition` / `PositionEntity` |
| `Scale` | `SetScale` / `ScaleEntity` |
| `Rotate` / `Rotation` | `SetRotation` / `RotateEntity` |
| `Color` | `EntityColor` |
| `Alpha` | `EntityAlpha` |
| `Move` / `Translate` / `Turn` | `MoveEntity` / `TranslateEntity` / `TurnEntity` |
| `Point` / `LookAt` | `PointEntity` |
| `Hide` / `Show` | `HideEntity` / `ShowEntity` |
| `Name` / `Parent` / `Texture` | `NameEntity` / `EntityParent` / `EntityTexture` |
| `Shininess` / `Specular` | `EntityShininess` / `EntitySpecular` |
| `Follow` | `CameraFollow` |

Weather: `WEATHER_CLEAR` `WEATHER_RAIN` `WEATHER_SNOW` `WEATHER_FOG` `WEATHER_STORM` (also `0`–`4`). `SetWeather(WEATHER_SNOW)` (1.5s blend). `SetWeatherTransition("storm", 0.85, 10)`.

`CreateList` / `ListAdd` / `ListGet` / `ListSet` / `ListCount` / `ListRemove` are interpreter lists (not `Dim` arrays).

`Replace`, `String`, and `Instr` with a start index are the rest of the classic string set. `ReadFile` / `WriteFile` / `OpenFile` plus `ReadLine` / `WriteLine` and the little-endian `Read*` / `Write*` calls are sequential files. A failed open is `0`. See [COMMANDS.md](COMMANDS.md).

## Debugging

```basic
Function Damage(hp, amount)
    Assert amount >= 0, "negative damage " + amount
    DebugLog "hp " + hp + " -> " + (hp - amount)
    If hp - amount < 0 Then DebugLog "overkill", "warn"
    Return hp - amount
End Function
```

`DebugLog msg$ [, level$]` prints `[debug] game.mb:3: hp 10 -> 7` on stdout. Level `"warn"` or `"error"` prints `[debug:warn]` / `[debug:error]` on stderr, so the IDE lists it under Problems. It is silent unless the game runs with `-debug`, with `MOON_DEBUG=1`, or from the IDE, so a shipped game stays quiet.

`Assert cond [, msg$]` does nothing when `cond` is true. When it is false the program stops with `game.mb:2: Assert failed: negative damage -3` and exit code 1, even inside the game loop after `Flip` (other command errors only print there). `Try` / `Catch` catches it like any runtime error.

`DebugBreak` pauses in the debugger at its line. Without `-debug` it does nothing.

`moon game.mb -debug [-break 10,20]` runs under the debugger. It pauses on `-break` lines, on `DebugBreak`, and on a failed `Assert`, prints the line and the variables in scope, and reads commands at `debug>`:

| Command | Meaning |
| --- | --- |
| `c` | Continue to the next breakpoint |
| `s` | Step into: the next statement, inside a `Function` or `Method` if this line calls one |
| `n` | Step over: the next statement at this call depth or shallower |
| `o` | Step out: run until the current `Function` / `Method` returns |
| `bt` | Call stack, innermost first: `#0 Sq game.mb:6`, `#1 (main) game.mb:14` |
| `locals` / `globals` / `vars` | Variables with values. Strings are quoted, arrays show their size and first elements, `Type` instances show their fields |
| `p expr` | Evaluate any expression in the paused frame: `p player.x + 1`, `p arr(2)` |
| `b 30` / `d 30` | Add or remove a breakpoint (`d` alone clears all) |
| `q` | Stop the program |

Names show without their `$` / `%` / `#` suffix. `-debugjson` prints each pause as one `@debug {...}` line (reason, line, depth, stack, locals, globals) and each `p` as `@eval {...}`. The IDE uses that form.

In the IDE, Ctrl+F5 runs with the debugger. F9 or a gutter click toggles a breakpoint. When paused, the line is highlighted and the Debug sidebar shows the call stack (click a frame to jump to its line), locals, globals, and a watch list that is re-evaluated at every pause. F5 continues, F10 steps over, F11 steps into, Shift+F11 steps out, Shift+F5 stops.

Line numbers are those of the main file. Lines inside `Include` / `Import` files are reported with their own line numbers but the main file's name, and a breakpoint on line 10 also stops on line 10 of an included file. A compiled game (`moon compile`) keeps `DebugLog` (under `MOON_DEBUG=1`) and `Assert`; `DebugBreak` compiles to nothing.

## Editor / language server

`moonsls` (also `moon lsp`) is a stdio LSP for `*.mb` files (language id `moonbasic`). The IDE looks for `moonsls` (`moonsls.exe` on Windows) in its `bin/`, and runs games with `moon`.

```powershell
go build -o moon.exe ./cmd/moon
go build -o moonsls.exe ./cmd/moonsls
.\moonsls.exe
```

Capabilities: full-document sync, parse diagnostics, hover, completion, go-to-definition and document symbols for functions in the same file. Cursor/VS Code: `.vscode/settings.json` associates `*.mb`; extension sources are in `editors/vscode`.

`Graphics` / `Graphics2D` open Ebiten. `Graphics3D` opens G3N (**OpenGL 3.3 core** required; 4.x optional). Call one of them before drawing.

`Flip` ends the current frame (see [ARCHITECTURE.md](ARCHITECTURE.md)). Escape / `WindowShouldClose` are ignored until the first `Flip`, so `While Not Input.KeyDown(1)` enters the loop. Still call `Flip` every frame. Demos often wait `frames > 8` before `Input.KeyHit(KEY_ESCAPE)`.
