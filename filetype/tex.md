Filetype/tex
=============

If you want to disable these recipes, set `g:sandwich_no_tex_ftplugin` (or `g:sandwich_no_plaintex_ftplugin` in case the filetype is `plaintex`) as true in your vimrc.

```vim
let g:sandwich_no_tex_ftplugin = 1
```

---

|   Surroundings   |        Input         |
|------------------|----------------------|
|   `` ` `` `'`    | `u'`, `l'`, `` l` `` |
|     `“` `”`      | `u"`                 |
|     `„` `“`      | `U"`, `ug`, `u,`     |
|     `«` `»`      | `u<`, `uf`           |
|  ``` `` ``` `''` | `l"`                 |
|  `` "` `` `"'`   | `L"`                 |
|  `,,` ``` `` ``` | `l,`                 |
|    `<<` `>>`     | `l<`                 |
|    `\{` `\}`     | `\{`                 |
|    `\[` `\]`     | `\[`                 |

---

|          Surroundings           | Input |
|---------------------------------|-------|
| `\left(` `\right)`              | `m(`  |
| `\left[` `\right]`              | `m[`  |
| `\left|` `\right|`              | `m|`  |
| `\left\{` `\right\}`            | `m{`  |
| `\left\langle ` `\right\rangle` | `m<`  |

The surroundings its input starting from **'m'** could be removed/replaced by a input `ma`, for example press `sdma`.

---

|          Surroundings                 |          Input           |
|---------------------------------------|--------------------------|
| `\bigleft(` `\bigright)`              | `M(`                     |
| `\bigleft[` `\bigright]`              | `M[`                     |
| `\bigleft|` `\bigright|`              | `M|`                     |
| `\bigleft\{` `\bigright\}`            | `M{`                     |
| `\bigleft\langle ` `\bigright\rangle` | `M<`                     |
| `\begingroup` `\endgroup`             | `gr`, `\gr`              |
| `\toprule` `\bottomrule`              | `tr`, `br`, `\tr`, `\br` |

---

|   Surroundings                    | Input |
|-----------------------------------|-------|
| `\{input}{` `}`                   | `c`   |
| `\begin{{input}}` `\end{{input}}` | `e`   |

These recipes ask user to input a string and then `{input}` is substituted by the input string.
As for the second recipe for environments, user can use `<Tab>` key to complete `{input}`, the completion items are loaded from `g:sandwich#filetype#tex#environments` (or `b:sandwich#filetype#tex#environments` if exists).
