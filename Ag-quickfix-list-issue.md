If you have problems with using Ag quickfix list try setting:

`set grepprg=ag\ --nocolor\ --nogroup\ --column`

you may add it to your `.vimrc` if it helps you.

Based on own experience I figured out that if you have just `set grepprg=ag` in your .vimrc quickfix list won't work.