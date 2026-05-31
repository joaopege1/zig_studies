# Tutorial básico de Zig

Versão de referência: Zig 0.13+. Compile arquivos isolados com `zig run arquivo.zig` e teste com `zig test arquivo.zig`.

## 1. Estrutura mínima

```zig
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, {s}!\n", .{"World"});
}
```

- `@import` é um *builtin* (todo builtin começa com `@`).
- `pub` torna a função visível fora do arquivo.
- `void` é o tipo de retorno (não retorna nada).
- `.{...}` é uma *anonymous struct literal* — é assim que se passam os argumentos do `print`.

## 2. Variáveis e constantes

```zig
const pi: f64 = 3.14159;   // imutável (preferida sempre que possível)
var contador: i32 = 0;     // mutável
contador += 1;

const inferido = 42;       // tipo inferido (comptime_int)
var texto: []const u8 = "oi"; // slice de bytes imutáveis (string)
```

Regras importantes:
- `const` é o padrão; só use `var` se precisar reatribuir.
- Toda variável declarada precisa ser usada — senão o compilador reclama. Para descartar use `_ = x;`.
- `comptime` força avaliação em tempo de compilação: `comptime var x = 0;`.

## 3. Tipos primitivos

| Categoria | Exemplos |
|-----------|----------|
| Inteiros com sinal | `i8`, `i16`, `i32`, `i64`, `i128`, `isize` |
| Inteiros sem sinal | `u8`, `u16`, `u32`, `u64`, `u128`, `usize` |
| Inteiros arbitrários | `i7`, `u3`, ... (qualquer bit width) |
| Float | `f16`, `f32`, `f64`, `f80`, `f128` |
| Booleano | `bool` (`true` / `false`) |
| Outros | `void`, `noreturn`, `type`, `anyopaque` |

## 4. Operadores aritméticos

```zig
const a: i32 = 10;
const b: i32 = 3;

const soma = a + b;       // 13
const div  = a / b;       // 3 (truncado para int)
const mod  = a % b;       // 1

// versões wrapping (não geram overflow):
const wrap = a +% b;
// versões saturating:
const sat  = a +| b;
```

Overflow em operação normal é **erro de runtime** em modo Debug — use `+%`, `-%`, `*%` se quiser wrap-around explícito.

## 5. Condições (`if`)

```zig
const x = 7;

if (x > 10) {
    std.debug.print("grande\n", .{});
} else if (x > 5) {
    std.debug.print("medio\n", .{});
} else {
    std.debug.print("pequeno\n", .{});
}

// if como expressão (ternário):
const sinal = if (x >= 0) "+" else "-";
```

`if` também funciona com opcionais e erros:

```zig
const maybe: ?i32 = 42;
if (maybe) |valor| {
    std.debug.print("tem valor: {d}\n", .{valor});
} else {
    std.debug.print("null\n", .{});
}
```

## 6. `switch`

```zig
const dia: u8 = 3;

const nome = switch (dia) {
    1 => "seg",
    2 => "ter",
    3 => "qua",
    4...5 => "qui-sex",   // intervalo inclusivo
    else => "fds",
};
```

- O `switch` precisa ser **exaustivo** (cobre todos os valores) — use `else` se necessário.
- Pode retornar valor (é uma expressão).

## 7. Loops

### `while`

```zig
var i: u32 = 0;
while (i < 5) : (i += 1) {
    std.debug.print("{d}\n", .{i});
}
```

A parte `: (i += 1)` é a *continue expression*, roda no fim de cada iteração (inclusive antes do `continue`).

### `for`

```zig
const nums = [_]i32{ 10, 20, 30, 40 };

// iterando valores:
for (nums) |n| {
    std.debug.print("{d}\n", .{n});
}

// com índice:
for (nums, 0..) |n, idx| {
    std.debug.print("{d} -> {d}\n", .{ idx, n });
}

// iterando faixa (sem array):
for (0..10) |k| {
    std.debug.print("{d} ", .{k});
}
```

`break` e `continue` funcionam normalmente. Loops podem ter rótulo:

```zig
outer: for (matriz) |linha| {
    for (linha) |v| {
        if (v == 0) break :outer;
    }
}
```

## 8. Arrays e slices

```zig
const fixo = [_]i32{ 1, 2, 3 };         // array [3]i32, tamanho fixo
const slice: []const i32 = fixo[0..2];  // slice → ponteiro + len
std.debug.print("len = {d}\n", .{slice.len});
```

Diferença chave: array tem tamanho no tipo (`[3]i32`); slice carrega tamanho em runtime (`[]i32`).

## 9. Funções

```zig
fn somar(a: i32, b: i32) i32 {
    return a + b;
}

pub fn dobrar(x: i32) i32 {
    return x * 2;
}
```

- Parâmetros são **imutáveis** dentro da função.
- `pub` é necessário só se for chamada de outro arquivo.

## 10. Erros (`!T` e `try`)

```zig
const MeuErro = error{ DivisaoPorZero };

fn dividir(a: i32, b: i32) MeuErro!i32 {
    if (b == 0) return MeuErro.DivisaoPorZero;
    return @divTrunc(a, b);
}

pub fn main() !void {
    const r = try dividir(10, 2);    // propaga erro se ocorrer
    std.debug.print("{d}\n", .{r});

    const r2 = dividir(10, 0) catch |err| blk: {
        std.debug.print("erro: {s}\n", .{@errorName(err)});
        break :blk 0;
    };
    _ = r2;
}
```

- `!T` significa "erro ou T".
- `try expr` = `expr catch |e| return e`.
- `catch` permite tratar; pode dar valor padrão: `const v = foo() catch 0;`.

## 11. Structs

```zig
const Ponto = struct {
    x: f32,
    y: f32,

    pub fn distancia(self: Ponto, outro: Ponto) f32 {
        const dx = self.x - outro.x;
        const dy = self.y - outro.y;
        return @sqrt(dx * dx + dy * dy);
    }
};

const p = Ponto{ .x = 1, .y = 2 };
const q = Ponto{ .x = 4, .y = 6 };
std.debug.print("d = {d}\n", .{p.distancia(q)});
```

## 12. Enums

```zig
const Cor = enum { vermelho, verde, azul };

const c = Cor.verde;
switch (c) {
    .vermelho => std.debug.print("R\n", .{}),
    .verde    => std.debug.print("G\n", .{}),
    .azul     => std.debug.print("B\n", .{}),
}
```

## 13. Opcionais (`?T`)

```zig
var nome: ?[]const u8 = null;
nome = "Joao";

// orelse: valor padrão
const real = nome orelse "anonimo";

// .? : asserta que não é null (panic se for)
const certeza = nome.?;
_ = real; _ = certeza;
```

## 14. Alocação de memória

Zig não tem alocador global escondido — você passa um `Allocator` explícito.

```zig
const std = @import("std");

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const alloc = gpa.allocator();

    const buf = try alloc.alloc(u8, 16);
    defer alloc.free(buf);

    @memset(buf, 0);
    std.debug.print("len={d}\n", .{buf.len});
}
```

- `defer` roda no fim do bloco (ótimo para liberar recursos).
- `errdefer` roda apenas se a função retornar erro.

## 15. Testes

```zig
const std = @import("std");

fn soma(a: i32, b: i32) i32 {
    return a + b;
}

test "soma simples" {
    try std.testing.expectEqual(@as(i32, 5), soma(2, 3));
}
```

Rode com:

```sh
zig test arquivo.zig
```

## 16. Comandos úteis do `zig`

```sh
zig run main.zig                  # compila e executa
zig build-exe main.zig            # gera executável
zig test arquivo.zig              # roda blocos `test`
zig fmt .                         # formata todos os .zig do diretório
zig build                         # usa build.zig do projeto
zig build run                     # padrão do template para rodar
```

## 17. Builtins que você vai usar muito

| Builtin | Para que serve |
|---------|----------------|
| `@import("std")` | importa módulo |
| `@as(T, x)` | cast explícito |
| `@intCast(x)` / `@floatCast(x)` | conversão entre numéricos |
| `@TypeOf(x)` | tipo de uma expressão |
| `@sizeOf(T)` | tamanho em bytes |
| `@memset` / `@memcpy` | manipulação de buffers |
| `@errorName(e)` | nome do erro como string |

---

Bom estudo. Quando travar em algo, `zig fmt` arruma formatação e `zig build-exe -fno-emit-bin arquivo.zig` faz só checagem de tipos sem gerar binário.
