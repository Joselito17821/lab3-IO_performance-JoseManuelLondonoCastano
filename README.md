# lab3-IO_performance-JoseManuelLondonoCastano

### 1. Especificaciones del equipo

| Parámetro | Valor Observado |
| --- | --- |
| **Sistema Operativo** |  Windows 11 Home Single Language|
| **CPU (Modelo y Frecuencia)** | Intel Core i5-11400H @ 2.70GHz |
| **Arquitectura y Núcleos** | x64 / 6 núcleos físicos, 12 lógicos |
| **Memoria RAM Total** |  16 GB DDR4 3200MHz (2x8 GB) |
| **Tecnología de Almacenamiento** | SSD NVMe PCIe Gen 3 |
| **Carga de CPU en Reposo (%)** | ~3% |

### 2. Resultados del experimento

#### Throughput empírico por tamaño de bloque
![Throughput](images/fig_throughput.png)

#### Tiempo empírico por tamaño de bloque
![Tiempo empírico](images/fig_tiempo_empirico.png)

#### Comparación tiempo empírico vs teórico — Secuencial
![Teoría vs práctica secuencial](images/fig_tiempo_teoria_vs_practica_secuencial.png)

#### Comparación tiempo empírico vs teórico — Aleatorio
![Teoría vs práctica aleatorio](images/fig_tiempo_teoria_vs_practica_aleatorio.png)

#### Ventaja del acceso secuencial sobre el aleatorio
![Speedup](images/fig_speedup.png)

### Análisis y conclusiones

**1. Diferencial de Desempeño**
El patrón de acceso más eficiente fue el secuencial en todos los tamaños de bloque. Con bloques de 4 KB el acceso secuencial alcanzó 1353 MiB/s frente a 687 MiB/s del aleatorio, resultando en una ventaja de aproximadamente 1.97x. Esta diferencia se reduce a medida que aumenta el tamaño de bloque, llegando a solo 1.14x con bloques de 256 KB. Esto es consistente con el modelo teórico de costo de I/O, donde el término AccessLatency × M penaliza más al acceso aleatorio cuanto mayor es el número de accesos no contiguos.

**2. Efecto del Tamaño de Bloque**
A medida que aumenta el tamaño de bloque el throughput del acceso aleatorio mejora significativamente, pasando de 687 MiB/s con 4 KB hasta 4490 MiB/s con 256 KB. Esto ocurre porque con bloques más grandes cada salto disperso trae más datos útiles, reduciendo la cantidad de operaciones necesarias para leer el mismo volumen de información y amortizando el costo del posicionamiento.

**3. Correlación con la Teoría**
El hardware se alejó más del modelo teórico en el acceso secuencial con bloques pequeños, donde el tiempo empírico fue 0.756 s frente a los 0.200 s predichos por el modelo. Esto se explica por la caché del sistema operativo que acelera lecturas pequeñas y por el overhead de realizar 262,144 operaciones individuales que el modelo no considera. En acceso aleatorio con bloques grandes la correlación fue mucho mejor, con tiempos casi idénticos al valor teórico.

**4. Costo de Acceso**
Aunque el SSD NVMe no tiene partes móviles y elimina el tiempo de seek y rotación de un HDD, el acceso aleatorio sigue siendo más costoso por dos razones: primero, el controlador interno del SSD se satura cuando recibe miles de solicitudes dispersas por segundo; segundo, los SSDs leen en páginas de 4-16 KB pero borran en bloques de 128-512 KB, lo que genera write amplification en accesos aleatorios pequeños. Esto se confirma en los resultados donde con bloques de 4 KB el aleatorio fue casi 2x más lento que el secuencial.

**5. Implicaciones en Sistemas**
Si estuviera diseñando un motor de base de datos utilizaría páginas de datos grandes (como 64 KB o 256 KB) para reducir el impacto del acceso aleatorio, tal como se evidenció en los resultados donde la ventaja del secuencial bajó de 1.97x a 1.14x al pasar de bloques de 4 KB a 256 KB. Además organizaría los datos relacionados de forma contigua en disco para favorecer el acceso secuencial, implementaría un buffer pool en RAM para cachear páginas frecuentes y usaría estructuras como B-Trees que minimizan los saltos aleatorios al disco.

### Conclusión

Después de haber realizado todos los pasos del laboratorio y con todo lo aprendido, concluyo que la información en disco se almacena en bloques, que representan la unidad mínima de transferencia, lo que significa que incluso si se necesita un solo byte el sistema debe leer el bloque completo.
Así mismo se observó que el acceso secuencial es mejor que el aleatorio ya que en el aleatorio cada bloque está en una ubicación distinta del disco, forzando al sistema a posicionarse en cada operación; por otro lado, en el secuencial siempre se hace la búsqueda uno tras otro minimizando los accesos físicos al disco. Esto aplica incluso en un SSD como el de este equipo, ya que aunque no tiene partes móviles, el controlador interno se satura con miles de solicitudes dispersas por segundo.
En cuanto al modelo teórico, predijo bien el comportamiento del acceso aleatorio, con curvas casi paralelas a las empíricas. Sin embargo en el acceso secuencial con bloques pequeños el modelo subestimó el tiempo real — con bloques de 4 KB el tiempo empírico fue 0.756 s frente a los 0.200 s predichos, porque el modelo no considera el overhead de las 262,144 operaciones individuales. Con bloques de 256 KB ambos convergieron casi perfectamente con un speedup de aproximadamente 1.97x del secuencial sobre el aleatorio.
Con base en estos hallazgos, en un motor de base de datos utilizaría páginas de datos grandes y almacenamiento contiguo para favorecer el acceso secuencial, reduciendo así el número de accesos físicos al disco y mejorando el rendimiento en la recuperación de registros.