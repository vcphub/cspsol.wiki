
# Problem
Use LpProblem() to create new problems.

```
prob = LpProblem("myProblem", LpMinimize)
```

# Variables

Use LpVariable() to create new variables.

```
x = LpVariable("x", 0, 3)
y = LpVariable("y", 0, 1)

```

# Constraints

Combine variables to create expressions and constraints, then add them to the problem:
```
prob += x + y <= 2
```

# Objective Function

If you add an expression (not a constraint), it will become the objective:
```
prob += -4*x + y
```

# Solve

```
status = prob.solve()
```

# Display Status and Solution

```
LpStatus[status]
value(x)
```
