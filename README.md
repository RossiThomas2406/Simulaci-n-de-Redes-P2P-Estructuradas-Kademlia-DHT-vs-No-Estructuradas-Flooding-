# Estudio de Sensibilidad del Parámetro $k$ en Redes P2P Kademlia: Compromiso entre Resiliencia al Churn y Overhead Operativo

## 1. Descripción del proyecto
Estudio experimental orientado a evaluar cuantitativamente el impacto de la variación sistemática del parámetro $k$ sobre la resiliencia (tasa de éxito o *Recall*) y el costo operativo (sobrecarga de mensajes y saltos lógicos) en redes P2P estructuradas basadas en el protocolo **Kademlia (DHT)** bajo distintos niveles de volatilidad (*churn*).

La especificación canónica de Kademlia fija $k = 20$ pensando en redes globales de millones de nodos. Este proyecto analiza su comportamiento en redes de escala acotada ($N = 1.000$ y $N = 5.000$ nodos) para identificar puntos de rendimientos decrecientes y determinar el valor óptimo de $k$ según la escala del despliegue.

---

## 2. Instalación

### Requisitos de hardware y sistema operativo
* **Hardware:** Procesador multicore estándar (x86_64 / ARM64) y al menos 4 GB de RAM (la simulación se ejecuta íntegramente en memoria).
* **Sistema operativo:** Multiplataforma (probado en Windows 10/11; compatible con distribuciones Linux y macOS).

### Lenguaje y dependencias
* **Lenguaje:** Python 3.12 (compatible con Python 3.10+).
* **Librerías requeridas:**
  * `numpy` (cálculos estadísticos y manejo numérico)
  * `pandas` (estructuración de datasets y exportación a CSV)
  * `scipy` (pruebas estadísticas no paramétricas U de Mann-Whitney)
  * `matplotlib` (generación de gráficos científicos en alta resolución a 300 DPI)
  * `pytest` (ejecución de la suite de pruebas unitarias)

### Instalación rápida
Desde la raíz del proyecto, instalá las dependencias necesarias ejecutando:

    pip install numpy pandas scipy matplotlib pytest

---

## 3. Herramientas y arquitectura experimental

El simulador fue desarrollado desde cero en Python 3.12 bajo un enfoque orientado a objetos y de eventos discretos en memoria (Espacio de Usuario / Ring 3), abstrayendo la capa de transporte físico (UDP/IP en Ring 0) mediante estructuras de datos y contadores lógicos:

* **`KademliaNode` (`simulador_p2p_sensibilidad_k.py`):** Modela cada *peer* individual con su identificador único de 160 bits (`NodeID`), tabla de enrutamiento dividida en 160 *k-buckets*, almacenamiento local clave-valor, cálculo de distancia métrica **XOR** ($d(x, y) = x \oplus y$) y política de reemplazo **Least-Recently Seen (LRS)** mediante mensajes `PING`.
* **`KademliaNetwork` (`simulador_p2p_sensibilidad_k.py`):** Orquesta el grafo lógico de la red, inicializa los $N$ nodos y sus *k-buckets* (*bootstrap*), ejecuta la replicación activa (`publish_key()`), realiza las búsquedas iterativas $\alpha$-concurrentes (`iterative_lookup()`) con resolución local inmediata (*local hit* en 0 mensajes y 0 saltos) y depuración reactiva de contactos caídos.
* **Mecanismo de replicación activa:** Al publicar una clave de 160 bits, se localizan los $k$ nodos activos más cercanos según distancia XOR y se almacena una réplica (`STORE`) en cada uno de ellos.
* **Modelo de churn (`apply_churn()`):** Implementa un *churn* estocástico balanceado por lotes entre la fase de publicación y la de búsqueda. Se desconecta aleatoriamente un porcentaje exacto de nodos activos y simultáneamente ingresan igual cantidad de nodos nuevos (con IDs aleatorios y un *bootstrap* inicial de $2k$ contactos), manteniendo constante el tamaño $N$ de la red.
* **Generación de topologías:** La topología lógica se construye dinámicamente en memoria a partir de los identificadores de 160 bits y el poblamiento inicial de los *k-buckets* (sin dependencias externas de grafos como NetworkX).
* **Aclaración sobre Flooding:** El mecanismo de inundación (*flooding*) **no** forma parte de la evaluación experimental final; se menciona únicamente como referencia teórica frente al enrutamiento estructurado $O(\log N)$ de Kademlia.

---

## 4. Ejecución

> **Nota:** Si los scripts se encuentran dentro de una subcarpeta (por ejemplo, `codigo/`), ubicarse previamente en ese directorio antes de ejecutar los comandos.

### 1. Validación unitaria del simulador
Antes de lanzar la batería experimental, ejecutar las 5 pruebas unitarias (política LRS, *local hit*, tolerancia parcial al *churn*, *churn* balanceado y convergencia del *lookup*):

    python -m pytest -v test_kademlia.py

### 2. Ejecución de las simulaciones y análisis estadístico
Ejecuta los 32 escenarios configurados en `simulador_p2p_sensibilidad_k.py` (10 repeticiones por escenario), genera los CSV de resultados y corre las pruebas U de Mann-Whitney:

    python simulador_p2p_sensibilidad_k.py

### 3. Generación de gráficos científicos
Procesa `resultados_sensibilidad_k_RESUMEN.csv` y exporta las figuras en formato PNG (300 DPI):

    python generar_graficos.py

---

## 5. Datos experimentales

* **Diseño factorial completo:** $2 \times 4 \times 4 = 32$ escenarios independientes.
* **Tamaños de red ($N$):** $1.000$ y $5.000$ nodos.
* **Valores de $k$ evaluados:** $k \in \{3, 8, 14, 20\}$.
* **Niveles de churn:** $0\%$, $10\%$, $20\%$ y $30\%$.
* **Variable de control fija:** Factor de concurrencia $\alpha = 3$.
* **Carga por corrida:** $150$ claves publicadas y $150$ búsquedas ejecutadas por repetición.
* **Reproducibilidad y repeticiones:** $10$ repeticiones independientes por escenario ($320$ simulaciones totales) utilizando semilla fija (`random.seed(42)` y `np.random.seed(42)`).

### Organización de los resultados generados
* `resultados_sensibilidad_k_RAW.csv`: Registros individuales de las 320 simulaciones con el desglose de mensajes por fase (`query_msgs_total`, `pub_lookup_msgs`, `pub_store_msgs`, `maintenance_msgs`), *Recall* y saltos promedio.
* `resultados_sensibilidad_k_RESUMEN.csv`: Métricas consolidadas por escenario (media $\pm$ desviación estándar e Índice de Trade-off).
* `resultados_estadisticos_mannwhitney.csv`: Resultados de las pruebas no paramétricas U de Mann-Whitney ($U$, $p$-valor y significancia con $\alpha = 0,05$) entre pares consecutivos de $k$.
* **Gráficos generados (`.png`):**
  * `figura1_tasa_exito_vs_churn.png`: Evolución del *Recall* (%) frente al *churn* en $N = 5.000$ con línea de referencia SLA (95%).
  * `figura2_mensajes_vs_k.png`: *Overhead* operativo puro por búsqueda según $k$ bajo 30% de *churn* ($N = 5.000$).
  * `figura3_indice_tradeoff_vs_k.png`: Curva del Índice de Trade-off (*Recall* / *Overhead*) bajo 30% de *churn*.
  * `figura4_saltos_vs_k.png`: Saltos lógicos promedio (*hops*) según $k$ bajo 30% de *churn* ($N = 5.000$).

---

## 6. Metodología

1. **Inicialización aislada:** Se construye la red de $N$ nodos y se pueblan los *k-buckets* iniciales. Luego se ejecuta `reset_maintenance_counters()` para excluir los mensajes del *bootstrap* y medir únicamente el tráfico operativo puro.
2. **Publicación y replicación:** Se publican 150 claves aleatorias almacenando $k$ réplicas activas por clave.
3. **Inyección de churn:** Se desconecta el porcentaje estipulado de nodos ($0\%$ a $30\%$) y se incorpora igual cantidad de nodos nuevos.
4. **Evaluación de disponibilidad y costo:** Se lanzan 150 consultas desde nodos activos aleatorios y se registran:
   * **Tasa de Éxito / Recall (%):** Porcentaje de claves recuperadas tras el *churn*.
   * **Overhead Operativo por Búsqueda:** Promedio de mensajes totales por consulta (búsqueda + publicación/STORE + PINGs LRS), excluyendo el *bootstrap*.
   * **Saltos Promedio (Hops):** Cantidad media de iteraciones lógicas por consulta.
5. **Criterio de comparación en dos etapas:**
   * **Filtro obligatorio (SLA):** Exigir un piso mínimo de confiabilidad de $\text{Recall} \ge 95\%$ bajo el escenario crítico de $30\%$ de *churn*.
   * **Eficiencia costo/beneficio:** Entre las configuraciones que cumplen el SLA, seleccionar la que maximiza el **Índice de Trade-off** $= \frac{\text{Recall (\%)}}{\text{Overhead Operativo}}$.
   * **Validación estadística:** Contraste de diferencias entre valores consecutivos de $k$ mediante la prueba U de Mann-Whitney ($\alpha = 0,05$).

---

## 7. Resultados y limitaciones

### Hallazgos principales (bajo escenario crítico de 30% de churn)
* **Colapso con $k = 3$:** Incumple ampliamente el SLA del 95% en ambas escalas, cayendo a $35,7\%$ de éxito en $N = 1.000$ y a $8,4\%$ en $N = 5.000$.
* **Óptimo en redes de $N = 1.000$ nodos ($k = 8$):** Alcanza $99,3\%$ de *Recall* con $38,8$ mensajes por consulta y un Índice de Trade-off máximo de **$2,559$** ($2,5$ saltos). Incrementar a $k = 14$ o $k = 20$ satura el *Recall* en $100\%$ ($p = 1,0000$ en Mann-Whitney) pero eleva el *overhead* un $27,6\%$ y un $64,4\%$ respectivamente ($p = 0,0002$).
* **Desplazamiento del óptimo en redes de $N = 5.000$ nodos ($k = 14$):** Al escalar la red, $k = 8$ cae a $73,3\%$ (incumpliendo el SLA) y el punto de equilibrio se desplaza a **$k = 14$**, logrando $99,6\%$ de *Recall*, $72,4$ mensajes por consulta, $3,2$ saltos e Índice de Trade-off máximo de **$1,375$**. El estándar canónico $k = 20$ resulta sobredimensionado en esta escala: exige un $18,5\%$ más de tráfico ($85,8$ mensajes) para ganar apenas $0,4$ puntos porcentuales de éxito, cayendo su índice a $1,166$.

### Limitaciones del simulador
* **Simulación lógica en memoria:** No ejecuta llamadas reales a sockets UDP ni atraviesa la pila de red del sistema operativo, por lo que no modela latencia física (RTT), *jitter* ni pérdida estocástica de paquetes en tránsito.
* **Churn discreto por lotes:** Las desconexiones se aplican en un instante discreto entre publicación y búsqueda, sin refresco periódico continuo de claves ni rotación progresiva en tiempo real.
* **Entorno sin nodos maliciosos:** No implementa mecanismos de mitigación contra ataques Sybil, Eclipse o envenenamiento de tablas de enrutamiento.

---

## 8. Autores y contexto académico
* **Thomas Hernán Rossi:** Autor principal y desarrollador.
* **Benjamín Chuquimango:** Coautor y director académico.
* **Institución:** Universidad Nacional de General Sarmiento (UNGS), 2026.
* **Contexto:** Trabajo Final de Sistemas Operativos y Redes 2 (SOR2), segundo cuatrimestre de 2026.

---

## 9. Estado y licencia
* **Estado:** Repositorio institucional privado, en revisión técnica y académica.
* **Licencia:** Pendiente de definición.

---

## 10. Citación
Pendiente de revisión académica y decisión sobre publicación.