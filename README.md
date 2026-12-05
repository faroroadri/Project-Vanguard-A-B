# Persona 1 – EDA y limpieza de los datos de navegación (web_data)
Fecha: 05/12/2026 · Notebook: notebooks/01_eda_web_data.ipynb · Output: data/processed/web_data_clean.csv

## Qué contienen los datos
Registro de la navegación de los clientes en el proceso digital. Cada fila es un paso (start, step_1, step_2, step_3, confirm) dentro de una visita. Jerarquía: cliente → visitante (dispositivo/navegador) → visita → pasos.

## Pasos de limpieza
1. Unión de pt_1 y pt_2 con pd.concat() (mismas columnas) → 755.405 registros.
2. Nulos: no hay valores nulos.
3. Duplicados: eliminadas 10.764 filas idénticas (~1,4 %) → 744.641 registros.
4. Identificadores: 120.157 clientes, 130.236 visitantes, 158.095 visitas. Jerarquía coherente.
5. Fechas: date_time convertida a datetime. Todos los registros entre 15/03/2017 y 20/06/2017 (periodo del experimento).
6. Pasos: 5 valores válidos, forma de embudo. Hay más "start" (234.999) que visitas (158.095) → los usuarios reinician el proceso.

## Columnas nuevas en el dataset limpio
- step_num: número del paso (start=0 … confirm=4).
- retroceso: True si el usuario vuelve a un paso anterior dentro de la misma visita.
- confirm_incompleto: True si la visita llega a "confirm" sin pasar por todos los pasos.

## Hallazgos clave
- ~25,6 % de las visitas (40.462) retroceden al menos una vez → base para el error rate.
- ~14,3 % de las visitas que confirman (12.828 de 89.826) no registran todos los pasos. Posible causa: proceso repartido en varias visitas. Se conservan y se marcan; hay que decidir juntas cómo tratarlas en los KPIs y mencionarlo como limitación.
- Las tasas (completion rate, error rate) deben calcularse por visita o por cliente, no contando filas.

## Decisiones de limpieza
- Se eliminan solo los errores de registro (duplicados exactos).
- Retrocesos y confirmaciones incompletas NO se eliminan: reflejan comportamiento real y son lo que queremos medir.

## Lo que necesito de la Persona 2
- Tabla con client_id (tipo int64) y variation (Control/Test), sin duplicados de client_id.
- Siguiente paso: cruzar web_data_clean con experiment_clients por client_id. Los clientes sin grupo asignado quedarán fuera del análisis A/B.