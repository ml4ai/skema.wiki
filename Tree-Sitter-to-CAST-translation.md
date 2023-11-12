## Comment Extraction


## Fortran

[Fortran Idioms](https://docs.google.com/document/d/1uoRHOhQroGUiyKVSFYihbKsTu1R4rLwMDv6n1i_9rqQ/edit#heading=h.a2avql1i5y9y)


## MATLAB
The following MATLAB idioms either have or will have CAST support

### Assignment

```matlab
x = 6;      % literal
y = x;      % identifier
z = x / y;  % operator  
```
Completed: PR #[527](https://github.com/ml4ai/skema/pull/527)

### Operators
MATLAB does not have augmented assignment operators such as `+=`, `%=`, etc.

```matlab
x = y * 2;    % Binary operator.  Completed, PR #532
x = -y;       % Unary operator.  Tests passing, Issue #635
x = y < 5;    % Comparison operator.  Tests passing, Issue #635
x = ~y        % Not operator, logical matrix inversion.  Implement with for loop
x(:,1) = y;   % Spread operator, implement as for loop, planned
x =           % Postfix operator, TODO
```
- PR #[532](https://github.com/ml4ai/skema/pull/532)
- Issue #[635](https://github.com/ml4ai/skema/issues/635)


### Conditionals
```matlab 
if x > 5
    y = 6
elseif x > 0
    y = x
else
    y = 0 
end
```
Completed: PR #[613](https://github.com/ml4ai/skema/pull/613)

### Switch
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
- CAST has no switch statement so these are translated into conditionals
- Review pending: PR #[634](https://github.com/ml4ai/skema/issues/634)
 
### For loop
```matlab
for k=1:8:2         % Vectorized for loop with step increment
   disp(k);
end
for k = [10 3 5 6]  % Range of matrix literal values
   disp(k);
end
```
In progress: Issue #[639](https://github.com/ml4ai/skema/issues/639)

### While loop
MATLAB while loops are not in the Waterloo model but should be supported.
```matlab
k = 1;
while k < 5
    k = k + 2;
    disp(k);
end
```
TODO

### Functions
```matlab 
function addition_demo = both(x, y)  
    both = x + y;
end

y = addition_demo (1, 3);
```
In progress: Issue #[562](https://github.com/ml4ai/skema/issues/562)

### Execution Control
- Continue statement: TODO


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