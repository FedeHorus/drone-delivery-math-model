# Urban Drone Logistics: 3D Trajectory & Feasibility Model

*[Leer en Español](README.es.md)*

Analytical geometry and propositional logic model evaluating flight paths, airspace clearance, battery autonomy, and scheduling constraints for an urban drone delivery network in Santa Fe, Argentina.

**Authors:** Lorenzo Alliot, Federico Alejandro Acevedo Haedo, Anabella Isabel Benavides Hormazábal

## Technical Overview
* **3D Spatial Modeling:** Mapped real-world coordinates from Google Earth for a central distribution hub and 6 delivery nodes in GeoGebra 3D, parameterizing ascent, cruise, and descent vectors between ground level ($z = 0$) and safe cruise altitude ($z = 105\text{ m}$, clearing the tallest urban structure at $98.5\text{ m}$).
* **Autonomy & Dispatch Constraints:** Calculated round-trip distances, flight durations at $11.11\text{ m/s}$, battery range ($\approx 20\text{ km}$, enabling 7–9 round trips per charge), and a 15-second takeoff/landing separation buffer.
* **Propositional Logic Validation:** Formalized operational feasibility rules ($P \land Q \rightarrow R$) governing maximum range and payload thresholds.

## Repository Contents
* `report/Drone_Delivery_Math_Model_EN.pdf` — Full Technical Report (English).
* `report/Modelo_Matematico_Reparto_Drones.pdf` — Full Technical Report & Appendices (Spanish).
* `README.es.md` — Project documentation in Spanish.
