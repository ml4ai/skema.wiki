## Comment Extraction


## Fortran

[Fortran Idioms](https://docs.google.com/document/d/1uoRHOhQroGUiyKVSFYihbKsTu1R4rLwMDv6n1i_9rqQ/edit#heading=h.a2avql1i5y9y)


## MATLAB
The following MATLAB idioms either have or will have CAST support

### Assignment

```matlab
x = 6;        % literal integer
x = 3.141;    % literal real
x = 'Bob';    % literal string
x = true;     % literal boolean
y = x;        % identifier
z = x / y;    % operator
m = [2 3 11]; % matrix
```
Completed: PR #[527](https://github.com/ml4ai/skema/pull/527), [641](https://github.com/ml4ai/skema/pull/641)

### Operators
MATLAB does not have augmented assignment operators such as `+=`, `%=`, `++` etc.


```matlab
x = y * 2;    % Binary operator. 
x = -y;       % Unary operator.
x = y < 5;    % Comparison operator.
z = x && y;   % Boolean operator.
x = ~y;       % Not operator, logical matrix inversion.
x(:,1) = y;   % Spread operator.
x = y';       % Postfix operator
```
Completed: PR #[532](https://github.com/ml4ai/skema/pull/532), #[641](https://github.com/ml4ai/skema/pull/641), #[671](https://github.com/ml4ai/skema/pull/671)

### Conditionals

#### if elseif else
```matlab 
if x == 'one'
    n = 1;
elseif x == 'two'
    n = 2;
else
    n = 0;
end
```
Completed: PR #[613](https://github.com/ml4ai/skema/pull/613)

#### Switch
CAST has no switch statement so these are translated into conditionals
```matlab
switch x
    case 'one'   % if
        n = 1;
    case 'two'   % elseif
        n = 2;
    otherwise    % else
        n = 0;
end
```
Completed, PR #[634](https://github.com/ml4ai/skema/issues/634)

### Loops 
MATLAB loops of all types will be translated into CAST Loop nodes.
#### For
```matlab
for k=1:8:2         % Vectorized with step increment
   disp(k);
end
for k = [10 3 5 6]  % Range of matrix literal values
   disp(k);
end
```
In progress: Issue #[639](https://github.com/ml4ai/skema/issues/639)

#### While
The Waterloo model does not contain while loops but these should be supported.
```matlab
k = 1;
while k < 5
    k = k + 2;
    disp(k);
end
```
TODO

### Functions

#### Definition
```matlab 
function addition_demo = both(x, y)  
    both = x + y;
end
```
Completed: PR #[671](https://github.com/ml4ai/skema/pull/671)

#### Call
```matlab 
y = addition_demo(1, 3);
```
Completed: PR #[641](https://github.com/ml4ai/skema/pull/641)

### Commands
```matlab 
clear all;
reset;
```
Completed: PR #[641](https://github.com/ml4ai/skema/pull/641)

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
Status: PR Created

PR: [#711](https://github.com/ml4ai/skema/pull/711)

#### Loops
Status: TBD

### Advanced Idioms/Idioms Specific to Python

## Comprehensions (List/Dict/Lambdas)

## Classes

#### Calls to super()
#### Inheritance

## Advanced Function Definitions

#### Nested function definitions
#### Star and Double-Star operators
#### Default Arguments
#### Keyword Args

## Imports

## Slicing

#### List/Array Slicing

## Decorators/Descriptors

## Generators

## Exception Handling

## With Clauses

## Variable introduction/declaration within conditionals
Initializing a variable within the bodies of a conditional, and then using it beyond the conditional. Currently only shows up in one instance in the Bucky model (nonvaccs variable). This requires more thought as to how to handle.
