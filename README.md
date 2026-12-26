# Estudio de perturbación de 3 cuerpos Sol-Urano

## Modelo y convenciones
- **Unidades:** UA, años y masas solares ($M_\odot$).
- **Constante gravitacional:** $G = 4\pi^2$ (definida en `config/seeds.json`).
- **Marco de contraste:** heliocéntrico para aislar el efecto del tercer cuerpo.

## Diseño del estudio (A → B → C)
- **Fase A (Control):** calibrar Velocity-Verlet y RK4 frente a `DOP853`, verificar invariantes y período orbital, y fijar la línea base numérica.
- **Fase B (Perturbación):** incorporar el tercer cuerpo con semieje mayor base fijo ($a_p$) y contrastar en marco heliocéntrico frente al control.
- **Fase C (Inversión y validación):** estimar masa y fase orbital inicial del perturbador, minimizar la función de costo con partición 80/20 y auditar sensibilidad y estabilidad del ajuste.

## Estructura del repositorio
```text
├── README.md
├── requirements.txt
├── .gitignore
├── config/
│   └── seeds.json
├── src/
│   ├── integrators.py
│   ├── phase_a_control.py
│   ├── phase_b_perturbation.py
│   └── phase_c_inversion.py
├── data/
│   └── .gitkeep
└── results/
    └── .gitkeep
