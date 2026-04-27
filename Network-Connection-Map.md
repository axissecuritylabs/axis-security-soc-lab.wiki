# Network Connection Map

High-severity identity alerts include a fifth investigation tab: Network Map. Renders a geographic and system-level connection diagram visualizing the full authentication chain.

| Element | Description |
|---|---|
| Node Diagram | Left-to-right nodes representing locations or systems. Orange: suspicious attempts. Red: confirmed malicious. Dotted: post-compromise downstream access. |
| Impossible Travel Banner | Appears when authentication events come from locations unreachable in elapsed time. Displays origin, destination, and time elapsed. |
| Connection Details Table | Source, target, protocol/port, and outcome per hop |
| Connection Timeline | Chronological event log with precise timestamps |

> **Investigation Tip:** Read the Connection Timeline from the earliest timestamp forward. The first event tells you the initial access method. The final events tell you the impact.