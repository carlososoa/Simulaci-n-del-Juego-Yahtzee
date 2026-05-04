# Simulaci-n-del-Juego-Yahtzee
Simulación del Juego Yahtzee mediante el Método de Montecarlo. Realizamos una simulación automática del juego Yahtzee clásico para dos jugadores, utilizando Python y el método de Montecarlo para modelar el azar de los dados bajo una distribución uniforme discreta


# 🎲 Implementación y Simulación del Juego Yahtzee

Este repositorio contiene la implementación y simulación de un juego de Yahtzee, incluyendo la definición de sus componentes, diversas estrategias de juego para los jugadores y un análisis estadístico de los resultados de la simulación. El objetivo es comparar el rendimiento de diferentes aproximaciones algorítmicas en un entorno competitivo.

## 📝 Descripción del Proyecto

El proyecto simula partidas de Yahtzee para evaluar estrategias de juego. Se han desarrollado las siguientes clases:

1.  **`Dados`**: Gestiona el lanzamiento y relanzamiento de los dados.
2.  **`Evaluador`**: Calcula la puntuación de una mano de dados para cada una de las categorías del Yahtzee.
3.  **`TarjetaPuntuacion`**: Administra el registro de puntos de un jugador, incluyendo bonos y total final.
4.  **`SimuladorYahtzee`**: Orquesta el desarrollo de partidas individuales y múltiples simulaciones.

Además, se han implementado cuatro tipos de jugadores con estrategias progresivamente más sofisticadas:

*   **`JugadorSimple`**: Estrategia básica de frecuencia pura.
*   **`JugadorMasComplejo`**: Prioriza la sección superior y sigue una lista de prioridades fija.
*   **`JugadorInteligente`**: Incorpora una política de "parada óptima" para jugadas de alto valor.
*   **`JugadorUltraPro`**: La estrategia más avanzada, con búsqueda de objetivos críticos y selección robusta de categorías.

## 🚀 Uso

El cuaderno está diseñado para ser ejecutado en Google Colab. Simplemente abre el archivo `.ipynb` en Colab, o súbelo a tu entorno local de Jupyter. Asegúrate de tener las bibliotecas `random`, `collections`, `scipy`, `pandas`, `matplotlib` y `seaborn` instaladas.

### Secciones Clave del Cuaderno:

*   **Clase Dados**: Definición y pruebas de la funcionalidad de los dados.
*   **Validación Estadística**: Prueba Chi-cuadrado para asegurar la uniformidad de los dados.
*   **Simulación de Probabilidad de Yahtzee**: Cálculo empírico de la probabilidad de obtener un Yahtzee en tres lanzamientos.
*   **Clases `Evaluador` y `TarjetaPuntuacion`**: Lógica central para el cálculo y registro de puntos.
*   **Clases de Jugadores (`JugadorSimple`, `JugadorMasComplejo`, `JugadorInteligente`, `JugadorUltraPro`)**: Implementación detallada de cada estrategia.
*   **Clase `SimuladorYahtzee`**: Motor de simulación para ejecutar partidas y analizar resultados.
*   **Panel de Simulación Interactiva**: Permite configurar y ejecutar simulaciones entre dos jugadores con diferentes estrategias.
*   **Análisis Estadístico y Visualizaciones**: Desglose del rendimiento de los jugadores por categoría y totales.
*   **Simulación Multijugador**: Confronta a todas las estrategias en un entorno competitivo para obtener un análisis comparativo.

## 📊 Conclusiones Clave

Los resultados de la simulación muestran una clara jerarquía entre las estrategias:

*   **Estrategias Principiantes (Simple/Complejo)**: Producen puntuaciones promedio de **135-145 puntos**. Son subóptimas debido a la falta de gestión de riesgos y la toma de decisiones cortoplacistas.
*   **Estrategias Avanzadas (Inteligente/UltraPro)**: Alcanzan **170-175 puntos** promedio. La implementación de la **parada óptima** (evitar relanzar jugadas ya fuertes) y la priorización de categorías de la sección superior son factores críticos para su éxito.

El análisis detallado revela que los jugadores exitosos sacrifican categorías de la sección inferior (como 'Chance' o 'Yahtzee' si no se logra un buen puntaje) para asegurar el **Bono de 35 puntos** de la sección superior.

## 📈 Mejoras Futuras

Para llevar estas estrategias a un nivel superior, se podría explorar:

1.  **Cálculo de Valor Esperado (EV)**: Implementar una toma de decisiones basada en el valor esperado de cada posible relanzamiento y asignación de categoría.
2.  **Lógica de Juego Tardío (End-game)**: Ajustar la agresividad y la priorización de categorías según el estado actual del juego (rondas restantes, puntos del oponente, categorías pendientes).

---
