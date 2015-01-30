## Rendere visibili file nascosti

Usare il comando [chflags](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/chflags.1.html):

```bash

$ chflags hidden ~/Library/

```

In particolare il flag `hidden` ha seguente significato:

```
hidden  set the hidden flag [Hide item from GUI]
```

