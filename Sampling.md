
## The problem
I want to compute <a href="https://www.codecogs.com/eqnedit.php?latex=\int_0^1\cos(x)\mathrm{d}x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\int_0^1\cos(x)\mathrm{d}x" title="\int_0^1\cos(x)\mathrm{d}x" /></a>.
## Solution 1
Learn calculus.
However, only very basic calculus is needed, it is too boring. I want to write code.
## Solution 2
We know <a href="https://www.codecogs.com/eqnedit.php?latex=\int_a^bf(x)\mathrm{d}x\approx(b-a)\frac{1}{N}\sum_{i=0}^{N-1}f(x_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\int_a^bf(x)\mathrm{d}x\approx(b-a)\frac{1}{N}\sum_{i=0}^{N-1}f(x_i)" title="\int_a^bf(x)\mathrm{d}x\approx(b-a)\frac{1}{N}\sum_{i=0}^{N-1}f(x_i)" /></a> where <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> is a random variable between <a href="https://www.codecogs.com/eqnedit.php?latex=a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a" title="a" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=b" target="_blank"><img src="https://latex.codecogs.com/gif.latex?b" title="b" /></a>.

So we can implement it (if you don't get the stuff above Google Monte Carlo integration).
```
from math import *
from random import *

a = 0
b = 1

def f(x):
  return cos(x)

N = 100

ans = 0
for i in range(0, N):
  ans += f(uniform(a, b))
ans *= (b - a) / N

print(ans)
```
The output `0.8521277931412102` which is Ok, it's slightly off from the real answer `0.841470984807896506652502321630298999622563060798371065672` (WolframAlpha said so) but it's Ok.

When we increase `N` to  `10000` the output becomes `0.8413960841862121` which is much closer.
### Remark
When we increase `N`, or sample count, the output becomes more accurate. As `N` approaches infinite, the output approaches the answer.
## Solution 2.1
We don't have to sample randomly right? And we all know Python random.uniform isn't real uniform. Let's try real uniform.
```
from math import *

a = 0
b = 1

def f(x):
  return cos(x)

N = 100

ans = 0
for i in range(0, N):
  t = float(i) / (N - 1)
  ans += f((1 - t) * a + t * b)
ans *= (b - a) / N

print(ans)
```
The output is `0.8407507033880158`. It looks better than random. But who cares.