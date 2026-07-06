flowchart TD
A([Start]) --> B[/Input grade/]
B --> C{Is grade >= 75?}
C -- Yes --> D[/Display Passed/]
C -- No --> E[/Display Failed/]
D --> F([End])
E --> F
