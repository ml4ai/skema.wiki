## Comment Extraction


## Fortran

[Fortran Idioms](https://docs.google.com/document/d/1uoRHOhQroGUiyKVSFYihbKsTu1R4rLwMDv6n1i_9rqQ/edit#heading=h.a2avql1i5y9y)


## MATLAB

### Assignment
```matlab
x = 5;
```
Done: PR #[527](https://github.com/ml4ai/skema/pull/527)

### Assignment with binary operator
```matlab
x = 2 + 3;
z = x / y + 1;
```
Done: PR #[532](https://github.com/ml4ai/skema/pull/532)
- add unary ops to binary ops to create a general “operators”

### Switch statement
```matlab
switch s
    case 'axis'
        n = 0;
    case 'bottom'
        n = -1;
    case 'top'
        n = -2;
end
```
In progress: Issue #[561](https://github.com/ml4ai/skema/issues/561)
 
### function def
```matlab
function n = times2(input)
    n = input * 2;
end
```
In progress: Issue #[562](https://github.com/ml4ai/skema/issues/562)

## if elseif else
Support CAST generation and validation testing of this code snippet: 
```matlab 
if x > 5
    y = 6
elseif x > 0
    y = x
else
    y = 0 
end
```
In progress: Issue #[593](https://github.com/ml4ai/skema/issues/593)


### control flow 
Status: TODO

- if statement/conditional/etc..
- loops (for/while/etc…)


## Python

Main issue that tracks Python tree-sitter to CAST port: [#489](https://github.com/ml4ai/skema/issues/489)

[Python Idioms](https://docs.google.com/document/d/19zjQ3LP2yUAlnJXFR8JqEwXYGMb8Pl0OHFUzwEJhglg/edit?usp=sharing)

### Foundational Idioms

#### Assignment

Status: Complete

PR: [#513](https://github.com/ml4ai/skema/pull/513)

Notes: 

#### Arithmetic Operations
Status: Complete

PR: [#545](https://github.com/ml4ai/skema/pull/545)

Notes:

#### Functions
Status: PR Created

PR: [#584](https://github.com/ml4ai/skema/pull/584)

Notes:

#### Conditionals
Status: TBD (To Be Done)

#### Loops
Status: TBD

### Advanced Idioms/Idioms Specific to Python

TBD