# Grigory Vaganov

**Backend & Software Engineer**

I build APIs and developer tools with C# / .NET and PostgreSQL. My projects explore distributed systems, data modeling, and algorithms, with an emphasis on clear business rules, partial failure, and reproducible tests.

## Selected projects

### [FightClub](https://github.com/rome-crypto/FightClub) — boxing management and simulation

An ASP.NET Core and PostgreSQL application for managing boxers, scheduling bouts, and simulating round-by-round results. Fight-ending rules and Elo updates live in the domain layer and can be tested independently of HTTP. The public demo runs simulations without changing shared records.

[Live demo](https://fightclub-portfolio-cv7m.onrender.com/) · [Walk through the code](https://github.com/rome-crypto/FightClub#follow-a-fight-through-the-code) · [Build and test](https://github.com/rome-crypto/FightClub#build-and-test)

### [Forma](https://github.com/rome-crypto/Forma) — parametric furniture studio

A Three.js configurator that generates shelving from a module grid. The browser and Node.js API use the same model to validate projects and calculate estimates. SQLite stores immutable snapshots; the model and snapshot API have separate tests.

[Live demo](https://rome-crypto.github.io/Forma/) · [Architecture and setup](https://github.com/rome-crypto/Forma#architecture)

### [Afterhours](https://github.com/rome-crypto/Afterhours) — evening route planner

A Leaflet itinerary planner for Lower Manhattan. It builds a local street graph from NYC Open Data and uses A* for walking estimates, then checks stop orders against opening hours. Tests cover route connectivity, closing conflicts, overnight scheduling, and the Node.js/SQLite snapshot API. Venues and hours are fictional.

[Live demo](https://rome-crypto.github.io/Afterhours/) · [Routing and scheduling](https://github.com/rome-crypto/Afterhours#how-it-works)

Open to remote, part-time work on API development, service integrations, and data automation.
