```rust
   Copyright (C) YoYoDyne Systems, Inc - All Rights Reserved
   Unauthorized copying of this file, via any medium is strictly prohibited
   Proprietary and confidential
   Written by Linus Torvalds 11th September 2016
```
```brainfuck
#include <stdio.h>

#define _(x) (x^42)
#define O int
#define o main
#define ___ puts
#define OOOO(x) ({char s[]={_(98),_(79),_(70),_(70),_(69),_(6),_(127),_(70),_(84),_(69),_(70),_(94),0};\
for(O i=0;s[i];++i)s[i]=((s[i])>>1);___(s);})
O o(){OOOO(0);}
```
