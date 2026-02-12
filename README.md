## Conceptos de Sharding y Particionamiento

**Horizontal Partitioning (Sharding)**: Dividir filas de una tabla entre múltiples nodos.  
**Vertical Partitioning**: Dividir columnas de una tabla en varias tablas.  

**Diferencias con Indexing**:  
- Indexing acelera queries en una sola base de datos.  
- Sharding distribuye datos en múltiples nodos para escalabilidad.  
- Ambos se pueden usar juntos.


## Shard Key Proposals

### Dataset 1: User Accounts
- Shard Key: user_id
- Estrategia: Hash-based
- Justificación: Alta cardinalidad, distribuye usuarios uniformemente, soporta queries por user_id.

### Dataset 2: Transactions
- Shard Key: transaction_date
- Estrategia: Range-based
- Justificación: Queries temporales frecuentes, permite añadir nodos según fechas, buen balance de escritura.

### Dataset 3: IoT Sensor Data
- Shard Key: device_id
- Estrategia: Hash-based
- Justificación: Cada dispositivo genera datos independientes, balance uniforme de writes.

### Dataset 4: Orders by Region
- Shard Key: region
- Estrategia: Range or Hash
- Justificación: Permite consultas por región, fácil de balancear si se agregan nodos.


## Risk Assessment

| Dataset | Hot Shards | Rebalance | Query Routing | Data Skew | Mitigación |
|---------|-----------|-----------|---------------|-----------|------------|
| User Accounts | Usuarios muy activos | Moderado | Simple | Bajo | Hash uniforme y monitorización |
| Transactions | Picos por fecha | Difícil | Medio | Medio | Range partition + múltiples nodos |
| IoT Sensor | Dispositivos activos | Moderado | Medio | Medio | Hash por device + rebalancing |
| Orders by Region | Regiones grandes | Bajo | Simple | Medio | Balance de carga y particionamiento |


## Final Sharding Design

| Dataset | Shard Key | Strategy | Beneficio Principal | Riesgo Principal | Mitigación |
|---------|-----------|---------|-------------------|-----------------|------------|
| User Accounts | user_id | Hash | Distribución uniforme | Hot shard | Monitorear actividad |
| Transactions | transaction_date | Range | Queries temporales rápidas | Picos de transacción | Range + nodos extra |
| IoT Sensor | device_id | Hash | Distribución uniforme de writes | Hot devices | Hash + rebalancing |
| Orders by Region | region | Range/Hash | Queries geográficas rápidas | Regiones grandes | Balance de carga |
