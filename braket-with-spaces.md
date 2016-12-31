# Braket with spaces

[vim-surround](https://github.com/tpope/vim-surround) adds spaces inside braket with `(` `[` `{` inputs, while vim-sandwich does not. If you want that behavior, add following recipes.

```vim
" if you have not copied default recipes
let g:sandwich#recipes = deepcopy(g:sandwich#default_recipes)

" add spaces inside braket
let g:sandwich#recipes += [
    \   {'buns': ["( ", " )"], 'nesting': 1, 'match_syntax': 1, 'input': ['('] },
    \   {'buns': ["[ ", " ]"], 'nesting': 1, 'match_syntax': 1, 'input': ['['] },
    \   {'buns': ["{ ", " }"], 'nesting': 1, 'match_syntax': 1, 'input': ['{'] },
    \ ]
```

See also [Introduce vim-surround keymappings](Introduce-vim-surround-keymappings).
