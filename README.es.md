# Modelo Matemático: Sistema de Reparto Urbano con Drones (Santa Fe, Argentina)

*[Read in English](README.md)*

Modelo de geometría analítica en $\mathbb{R}^3$ y lógica proposicional para evaluar trayectorias de vuelo, alturas de seguridad, autonomía de batería y restricciones operativas en una red urbana de entrega con drones.

**Autores:** Lorenzo Alliot, Federico Alejandro Acevedo Haedo, Anabella Isabel Benavides Hormazábal

## Resumen Técnico
* **Modelado Espacial 3D:** Extracción de coordenadas reales mediante Google Earth para un centro de operaciones y 6 nodos de entrega, parametrizando desplazamientos verticales y horizontales en GeoGebra 3D entre el plano base ($z = 0$) y el plano de vuelo seguro ($z = 105\text{ m}$, superando la altura máxima edilicia de $98,5\text{ m}$).
* **Autonomía y Restricciones Operativas:** Cálculo de distancias totales de ida y vuelta, tiempos de vuelo a $11,11\text{ m/s}$, autonomía de batería ($\approx 20\text{ km}$, permitiendo entre 7 y 9 viajes por carga) y protocolo de separación de 15 segundos entre despegues y aterrizajes.
* **Validación por Lógica Proposicional:** Formalización de condiciones de viabilidad operativa ($P \land Q \rightarrow R$) sobre distancia máxima y carga útil.

## Contenido del Repositorio
* `report/Modelo_Matematico_Reparto_Drones.pdf` — Informe Técnico Completo y Anexos (Español).
* `report/Drone_Delivery_Math_Model_EN.pdf` — Informe Técnico Completo (Inglés).
* `README.md` — Documentación del proyecto en inglés.
