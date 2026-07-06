flowchart TD
A([Start]) --> B[/three quiz/]
B --> C{computes the average}
C -- Yes --> D[/Display Passed/]
C -- No --> E[/Display Failed/]
D --> F([End])
E --> F