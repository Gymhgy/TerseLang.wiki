# Unary

----

## Number

-------------------
| Symbol | Description | Output Type |
---------|-------------|-------------|
| 经 | Stores the current value into the assignable variable "间" | Number |
| 妈 | Makes the first autofill in this scope the current value | Number |
| 用 | Return length of number, inc. decimal point | Number |
| 打 | Negate the number | Number |
| 地 | Double the number | Number |
| 再 | Halve (not rounded) | Number |
| 因 | Increment | Number |
| 呢 | Decrement | Number |
| 女 | Convert to string | String |
| 告 | Convert to base-10 digit array | List |
| 最 | Convert to hexadecimal string | Number |
| 手 | Convert to binary string | Number |
| 前 | 1 if 0, else 0 | Number |
| 找 | Absolute value | Number |
| 行 | Factorial (Note: Returns the caller if caller is negative) | Number |
| 快 | Square root | Number |
| 而 | Square | Number |
| 先 | Range \[1..x\] (inclusive) | List |
| 像 | Binary complement | Number |
| 等 | Number parity | Number |
| 被 | Round up | Number |
| 从 | Round down | Number |
| 明 | Sign | Number |
| 中 | To character | String |

## String

-------------------
| Symbol | Description | Output Type |
---------|-------------|-------------|
| 经 | Stores the current expression result into the assignable variable "间" | String |
| 妈 | Makes the first autofill in this scope the current value | String |
| 用 | Length | Number |
| 打 | Reverse | String |
| 地 | 1st char | String |
| 再 | Last char | String |
| 因 | To number (returns caller string if not parsable) | Number/String |
| 呢 | To char array | List[String] |
| 女 | Split on " " | List[String] |
| 告 | Split on newline "\n" | String |
| 最 | Array of char values, or just an int if length 1 | List[Number]/Number |
| 手 | All permutations of the string | List[String] |
| 前 | To Upper | String |
| 找 | To Lower | String |
| 行 | Repeat itself, twice | String |
| 快 | Split on newlines, then transpose rows and columns, then rejoin with newlines | String |
| 而 | Unique chars in order they appear | String |
| 死 | All subsections | List[String] |
| 先 |  | String |
| 像 |  | String |
| 等 |  | String |
| 被 |  | String |
| 从 |  | String |
| 明 |  | String |
| 中 |  | String |

## List

-------------------
| Symbol | Description | Output Type |
---------|-------------|-------------|
| 经 | Stores the current expression result into the assignable variable "间" | List |
| 妈 | Makes the first autofill in this scope the current value | List |
| 用 | Length | Number |
| 打 | Reverse the list | List |
| 地 | 1st element | T |
| 再 | Last element | T |
| 因 | Sort | List |
| 呢 | Concatenate | List |
| 女 | Join w/ " " | String |
| 告 | Join w/ "\n" | String |
| 最 | Sum (Map strings by parsing them or 0, lists to 0) | Humber |
| 手 | Product (Map strings by parsing them or 1, lists to 1) | Number |
| 前 | Flatten Completely | List |
| 找 | Remove first | List |
| 行 | Max (Strings to parsed or NegativeInfinity, lists to NegativeInfinity) | List |
| 快 | Min (Strings to parsed or PositiveInfinity, lists to PositiveInfinity) | Number |
| 而 | Cumulative Sum (Strings to parsed or 0, lists to 0) | Number |
| 死 | Subsections (inc. self) | List |
| 先 | Permutations | List |
| 像 | Combinations | List |
| 等 | Group | List |
| 被 |  | List |
| 从 |  | List |
| 明 |  | List |
| 中 |  | List |



# Binary

----

## Number

-------------------
| Symbol | Argument Type | Description | Output Type | Tier 0 | 1 | 2 |
---------|---------------|-------------|-------------|--------|---|---|
| 和 | Number | Addition | Number | `们` | `a` | `A` |
| 和 | String | Append s to N | String | `们` | `a` | `A` |
| 和 | List | Prepend N to l | List | `们` | `a` | `A` |
| 真 | Number | Subtraction | Number | `一` | `c` | `C` |
| 真 | Number | Multiplication | Number | `一` | `c` | `C` |
| 现 | Number | Division | Number | `他` | `d` | `D` |
| 做 | Number | Range [x..y] | List | `么` | `e` | `E` |
| 大 | Number | Modulus | Number | `在` | `f` | `F` |
| 啊 | Number | Round up to nearest multiple of n | Number | `有` | `g` | `G` |
| 怎 | Number | Round down to nearest multiple of n | Number | `个` | `h` | `H` |
| 出 | Number | To nth power of 10, multplied by N | Number | `好` | `i` | `I` |
| 点 | Number | Compare: N == n -> 0, N > n -> 1, N < n -> -1 | Number | `来` | `j` | `J` |
| 起 | Number | Coprime N to n | Number | `人` | `k` | `K` |
| 天 | Number | Smaller of caller and argument | Number | `那` | `l` | `L` |
| 把 | Number | Larger of N and n | Number | `要` | `m` | `M` |
| 开 | Number | n - N (subtraction but reversed) | Number | `会` | `n` | `N` |
| 让 | Number | N to nth power | Number | `就` | `o` | `O` |
| 给 | Number | nth root of N | Number | `什` | `p` | `P` |
| 但 | Number | Round to nearest multiple of n | Number | `没` | `q` | `Q` |
| 谢 | Number | Base n string | String | `到` | `r` | `R` |
| 谢 | String | Base s string | String | `到` | `r` | `R` |
| 谢 | String | Base s string | String | `到` | `r` | `R` |
| 着 | Number | DivRem | List | `说` | `s` | `S` |
| 只 | Lambda[Number] | First integer greater than or equal to x that fulfills the lambda | Number | `吗` | `t` | `T` |
| 些 | String | Get Nth character of s | String | `为` | `u` | `U` |
| 些 | List | Get Nth character of l | T | `为` | `u` | `U` |
| 如 | Lambda[Number] | Create range [0..N), then map it with Lambda | List | `想` | `v` | `V` |
| 家 | Number |  | Number | `能` | `w` | `W` |
| 后 | Number |  | Number | `上` | `x` | `X` |
| 儿 | Number |  | Number | `去` | `y` | `Y` |
| 多 | Number |  | Number | `道` | `z` | `Z` |
| 意 | Number |  | Number | `她` | `^` | `!` |
| 别 | Number |  | Number | `很` | `_` | `#` |
| 所 | Number |  | Number | `看` | `` ` `` | `$` |
| 话 | Number |  | Number | `可` | `{` | `%` |
| 小 | Number |  | Number | `知` | `\|` | `&` |
| 自 | Number |  | Number | `得` | `~` | `(` |
| 回 | Number |  | Number | `过` | `？` | `*` |
| 然 | Number |  | Number | `吧` | `、` | `+` |
| 果 | Number |  | Number | `还` | `！` | `,` |
| 发 | Number |  | Number | `对` | `￥` | `-` |
| 见 | Number |  | Number | `里` | `…` | `/` |
| 心 | Number |  | Number | `以` | `（` | `:` |
| 走 | Number |  | Number | `都` | `—` | `;` |
| 定 | Number |  | Number | `事` | `你` | `<` |
| 听 | Number |  | Number | `子` | `我` | `=` |
| 觉 | Number |  | Number | `生` | `的` | `>` |
| 太 | Number |  | Number | `时` | `是` | `?` |
| 该 | Number | Pair | List | `样` | `了` | `@` |
| 该 | String | Pair | List | `样` | `了` | `@` |
| 该 | List | Pair | List | `样` | `了` | `@` |
| 当 | Number | Equals | Number | `也` | `不` | `\` |
| 当 | String | Equals | Number | `也` | `不` | `\` |
| 当 | List | Equals | Number | `也` | `不` | `\` |

## String

-------------------
| Symbol | Argument Type | Description | Output Type | Tier 0 | 1 | 2 |
---------|---------------|-------------|-------------|--------|---|---|
| 和 | String | Concatenation | String | `们` | `a` | `A` |
| 和 | Number | Concatenation | String | `们` | `a` | `A` |
| 和 | Number | Prepend S to l | String | `们` | `a` | `A` |
| 下 | String | Split S on s | List | `这` | `b` | `B` |
| 下 | Number | Split S on n | List | `这` | `b` | `B` |
| 真 | String | Prepend S with s | String | `一` | `c` | `C` |
| 现 | Number | Split S into chunks of size n | List | `他` | `d` | `D` |
| 做 | Number | Split S into n chunks containing consecutive elements | List | `么` | `e` | `E` |
| 大 | String | First index of s within S | Number | `在` | `f` | `F` |
| 啊 | String | Last index of s within S | Number | `有` | `g` | `G` |
| 怎 | String | All indexes of s within S | List | `个` | `h` | `H` |
| 怎 | String | All indexes of s within S | List | `个` | `h` | `H` |
| 出 | String | Delete all instances of s from S | String | `好` | `i` | `I` |
| 出 | List | For each pair of strings (s1, s2) in l, replace each instance of s1 in S with s2. If there are odd number of elements in l, for the last element it is replaced with empty string | String | `好` | `i` | `I` |
| 出 | string | Delete all instances of s from S | String | `好` | `i` | `I` |
| 出 | string | For each pair of strings (s1, s2) in l, replace each instance of s1 in S with s2. If there are odd number of elements in l, for the last element it is replaced with empty string | String | `好` | `i` | `I` |
| 点 | Lambda[T,Number] | Map | List | `来` | `j` | `J` |
| 起 | Lambda[T,Number] | Filter | String | `人` | `k` | `K` |
| 天 | Lambda[T,Number] | Group By | List[List[String]] | `那` | `l` | `L` |
| 把 | Lambda[String,Number] | Filter out truthy | String | `要` | `m` | `M` |
| 开 | Lambda[String,Number] | Reduce | List | `会` | `n` | `N` |
| 让 | Lambda[T,Number] | Culmulative Reduction | List | `就` | `o` | `O` |
| 给 | String | Sum with lambda | Number | `什` | `p` | `P` |
| 但 | Lambda[T,Number] | Cumulative Sum with lambda | List | `没` | `q` | `Q` |
| 谢 | Number | Take first n elements of S | List | `到` | `r` | `R` |
| 着 | Number | Take last n elements of S | List | `说` | `s` | `S` |
| 只 | Lambda[String,Number] | Take while lambda returns true | String | `吗` | `t` | `T` |
| 些 | Number | Skip first n elements of S | String | `为` | `u` | `U` |
| 如 | Number | Skip last n elements of S | String | `想` | `v` | `V` |
| 家 | Lambda[T,Number] | Skip while lambda returns true | String | `能` | `w` | `W` |
| 后 | Lambda[T,Number] | Sort with lambda | List | `上` | `x` | `X` |
| 儿 | Lambda[T,Number] | Sort descending with lambda | List | `去` | `y` | `Y` |
| 多 | Number | Get nth char (negative gets from back) | String | `道` | `z` | `Z` |
| 多 | List | Foreach value in l, get nth element (negative gets from back) | List | `道` | `z` | `Z` |
| 意 | Number | Contains the certain VObject (in this case number) | Number | `她` | `^` | `!` |
| 意 | String | Contains the certain VObject (in this case string) | Number | `她` | `^` | `!` |
| 别 | String | Remove all characters in s from S | String | `很` | `_` | `#` |
| 别 | Number | Remove all characters in n from S | String | `很` | `_` | `#` |
| 所 | Number | Convert S from base-n string to base-10 integer, else returns itself if invalid (supports base 2 - 36) | String/Number | `看` | `` ` `` | `$` |
| 所 | String | Convert S from base-s string to base-10 integer, else returns itself if invalid | String/Number | `看` | `` ` `` | `$` |
| 话 | String | Remove all | String | `可` | `{` | `%` |
| 小 | String |  | String | `知` | `\|` | `&` |
| 自 | String |  | String | `得` | `~` | `(` |
| 回 | String |  | String | `过` | `？` | `*` |
| 然 | String |  | String | `吧` | `、` | `+` |
| 果 | String |  | String | `还` | `！` | `,` |
| 发 | String |  | String | `对` | `￥` | `-` |
| 见 | String |  | String | `里` | `…` | `/` |
| 心 | String |  | String | `以` | `（` | `:` |
| 走 | String |  | String | `都` | `—` | `;` |
| 定 | String |  | String | `事` | `你` | `<` |
| 听 | String |  | String | `子` | `我` | `=` |
| 觉 | String |  | String | `生` | `的` | `>` |
| 太 | String |  | String | `时` | `是` | `?` |
| 该 | String | Pair | List | `样` | `了` | `@` |
| 该 | Number | Pair | List | `样` | `了` | `@` |
| 该 | List | Pair | List | `样` | `了` | `@` |
| 当 | List | Equals | Number | `也` | `不` | `\` |
| 当 | String | Equals | Number | `也` | `不` | `\` |
| 当 | Number | Equals | Number | `也` | `不` | `\` |

## List

-------------------
| Symbol | Argument Type | Description | Output Type | Tier 0 | 1 | 2 |
---------|---------------|-------------|-------------|--------|---|---|
| 和 | List | Concatenation | List | `们` | `a` | `A` |
| 和 | String | Append s to L | List | `们` | `a` | `A` |
| 和 | Number | Append n to L | List | `们` | `a` | `A` |
| 下 | String | Join L on s | String | `这` | `b` | `B` |
| 下 | Number | Join L on n | List | `这` | `b` | `B` |
| 真 | List | Prepend l to L | List | `一` | `c` | `C` |
| 现 | Number | Split S into chunks of size n | List | `他` | `d` | `D` |
| 做 | List | Split S into n chunks | List | `么` | `e` | `E` |
| 大 | List | First index of s within S | List | `在` | `f` | `F` |
| 啊 | List | Last index of s within S | List | `有` | `g` | `G` |
| 怎 | List | All indexes of s within S | List | `个` | `h` | `H` |
| 怎 | String | All indexes of s within S | List | `个` | `h` | `H` |
| 怎 | List | All indexes of s within S | List | `个` | `h` | `H` |
| 出 | String | Delete all instances of s from L | List | `好` | `i` | `I` |
| 出 | Number | Delete all instances of s from L | List | `好` | `i` | `I` |
| 点 | Lambda[T,Number] | Map | List | `来` | `j` | `J` |
| 起 | Lambda[T,Number] | Filter | List | `人` | `k` | `K` |
| 天 | Lambda[T,Number] | Group By | List | `那` | `l` | `L` |
| 把 | Lambda[T,Number] | Filter out truthy | List | `要` | `m` | `M` |
| 开 | Lambda[T,Number] | Reduce | List | `会` | `n` | `N` |
| 让 | Lambda[T,Number] | Culmulative Reduction | List | `就` | `o` | `O` |
| 给 | Lambda[T,Number] | Sum with lambda | Number | `什` | `p` | `P` |
| 但 | Lambda[T,Number] | Cumulative Sum with lambda | List | `没` | `q` | `Q` |
| 谢 | Number | Take first n elements of L | List | `到` | `r` | `R` |
| 着 | Number | Take last n elements of L | List | `说` | `s` | `S` |
| 只 | Lambda[T,Number] | Take while lambda returns true | List | `吗` | `t` | `T` |
| 些 | Number | Skip first n elements of L | List | `为` | `u` | `U` |
| 如 | Number | Skip last n elements of L | List | `想` | `v` | `V` |
| 家 | Lambda[T,Number] | Skip while lambda returns true | List | `能` | `w` | `W` |
| 后 | Lambda[T,Number] | Sort with lambda | List | `上` | `x` | `X` |
| 儿 | Lambda[T,Number] | Sort descending with lambda | List | `去` | `y` | `Y` |
| 多 | Number | Get nth element (negative gets from back) | T | `道` | `z` | `Z` |
| 多 | List | Foreach value in l, get nth element (negative gets from back) | List | `道` | `z` | `Z` |
| 意 | List | Contains the certain VObject (in this case list) | Number | `她` | `^` | `!` |
| 意 | Number | Contains the certain VObject (in this case number) | Number | `她` | `^` | `!` |
| 意 | String | Contains the certain VObject (in this case string) | Number | `她` | `^` | `!` |
| 别 | Lambda[T, Number] | Given that L is of the structure [l, n] or [n,l], repeatedly pass the last element into the lambda and append it onto l until l is of n length, then return the nth element of l | T | `很` | `_` | `#` |
| 所 | Lambda[T, Number] | Given that L is of the structure [l, n] or [n,l], repeatedly pass the last element into the lambda and append it onto l until l is of n length, then return the first n elements of l | T | `看` | `` ` `` | `$` |
| 话 | List |  | List | `可` | `{` | `%` |
| 小 | List |  | List | `知` | `\|` | `&` |
| 自 | List |  | List | `得` | `~` | `(` |
| 回 | List |  | List | `过` | `？` | `*` |
| 然 | List |  | List | `吧` | `、` | `+` |
| 果 | List |  | List | `还` | `！` | `,` |
| 发 | List |  | List | `对` | `￥` | `-` |
| 见 | List |  | List | `里` | `…` | `/` |
| 心 | List |  | List | `以` | `（` | `:` |
| 走 | List |  | List | `都` | `—` | `;` |
| 定 | List |  | List | `事` | `你` | `<` |
| 听 | List |  | List | `子` | `我` | `=` |
| 觉 | List |  | List | `生` | `的` | `>` |
| 太 | List |  | List | `时` | `是` | `?` |
| 该 | List | Pair | List | `样` | `了` | `@` |
| 该 | Number | Pair | List | `样` | `了` | `@` |
| 该 | String | Pair | List | `样` | `了` | `@` |
| 当 | List | Equals | Number | `也` | `不` | `\` |
| 当 | String | Equals | Number | `也` | `不` | `\` |
| 当 | Number | Equals | Number | `也` | `不` | `\` |
