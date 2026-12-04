# ExpNo:10 Implementation of Classical Planning Algorithm
# Algorithm or Steps Involved:
<ol>
  <li>Define the initial state</li>
  <li>Define the goal state</li>
  <li>Define the actions</li>
  <li>Find a <b>plan</b> to reach the goal state</li>
  <li>Print the plan</li>
</ol>

# Example - 1
```
initial_state = {'A': 'Table', 'B': 'Table'}
goal_state = {'A': 'B', 'B': 'Table'}

actions = {
    'move_A_to_B': {'precondition': {'A': 'Table', 'B': 'Table'}, 'effect': {'A': 'B'}},
    'move_B_to_Table': {'precondition': {'A': 'Table', 'B': 'B'}, 'effect': {'B': 'Table'}}
}

plan = find_plan(initial_state, goal_state, actions)
print(plan)
```
# Output:
```
['move_A_to_B']
```
# Example - 2
```
initial_state = {'A': 'Table', 'B': 'Table', 'C': 'Table'}
goal_state = {'A': 'B', 'B': 'C', 'C': 'Table'}

actions = {
    'move_A_to_B': {'precondition': {'A': 'Table', 'B': 'Table'}, 'effect': {'A': 'B'}},
    'move_B_to_C': {'precondition': {'A': 'B', 'B': 'Table', 'C': 'Table'}, 'effect': {'B': 'C'}},
    'move_C_to_Table': {'precondition': {'A': 'B', 'B': 'C', 'C': 'C'}, 'effect': {'C': 'Table'}}
}

plan = find_plan(initial_state, goal_state, actions)
print(plan)
```
# Output:
```
['move_A_to_B', 'move_B_to_C']
```

## Program :

```python

def find_plan(initial, goal, actions):
    queue = [(initial, [])]
    visited = []

    while queue:
        state, plan = queue.pop(0)

        if all(state.get(k) == v for k, v in goal.items()):
            return plan

        key = tuple(sorted(state.items()))

        if key not in visited:
            visited.append(key)

            for name, action in actions.items():
                if all(state.get(k) == v for k, v in action['precondition'].items()):
                    new_state = state.copy()
                    new_state.update(action['effect'])
                    queue.append((new_state, plan + [name]))

    return None


# Example 1
initial = {'A':'Table', 'B':'Table'}
goal = {'A':'B', 'B':'Table'}

actions = {
    'move_A_to_B': {
        'precondition': {'A':'Table', 'B':'Table'},
        'effect': {'A':'B'}
    }
}

print("Example 1:", find_plan(initial, goal, actions))


# Example 2
initial = {'A':'Table', 'B':'Table', 'C':'Table'}
goal = {'A':'B', 'B':'C', 'C':'Table'}

actions = {
    'move_A_to_B': {
        'precondition': {'A':'Table', 'B':'Table'},
        'effect': {'A':'B'}
    },
    'move_B_to_C': {
        'precondition': {'A':'B', 'B':'Table', 'C':'Table'},
        'effect': {'B':'C'}
    }
}

print("Example 2:", find_plan(initial, goal, actions))


# Example 3
initial = {'A':'Table', 'B':'Table'}
goal = {'A':'Table', 'B':'Table'}

print("Example 3:", find_plan(initial, goal, {}))


```

## Output :


<img width="577" height="90" alt="image" src="https://github.com/user-attachments/assets/670664d1-6ae9-4532-bb96-b7e26b4b4ab9" />
