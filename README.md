# Oil_Center-
Gestión de almacenamiento, inventario y despacho de SKU de aceite de origen marino

---

# Informe del proyecto

## ¿Qué es?
Oil Center es una página web que **simula un centro de almacenamiento de aceite de pescado**. Muestra los estanques (silos) en una maqueta 3D y permite practicar cómo entra el aceite, cómo se guarda y cómo sale.

Es una simulación: no está conectada a equipos ni a una planta real.

## ¿Para qué sirve?
Sirve para responder de forma rápida preguntas como estas:

- ¿Cuánto aceite hay guardado?
- ¿En qué silo está cada tipo de aceite?
- ¿Qué lotes hay dentro de cada silo?
- ¿Qué camiones entraron y salieron?
- ¿Hay algún problema de nivel o de temperatura?

## Datos principales

| Dato | Valor |
|---|---|
| Cantidad de silos | 6 (S-01 a S-06) |
| Capacidad de cada silo | 25.000 toneladas |
| Capacidad total | 150.000 toneladas |
| Llenado máximo permitido al recibir | 98 % |
| Tipos de aceite | Cuerpo de pescado, hígado de bacalao, krill y salmón |

## ¿Cómo funciona?

### 1. Recepción (llega un camión)
1. Se anotan los datos: camión, silo de destino, tipo de aceite, cantidad y temperatura.
2. Se anotan los resultados del laboratorio.
3. El sistema revisa que todo esté correcto.
4. Si está bien, el camión descarga y el silo se llena. Si no, el lote se rechaza y se explica el motivo.

### 2. Reglas de revisión
Los límites de laboratorio son valores de ejemplo.

| Revisión | Se acepta si... |
|---|---|
| Acidez | es de 3,0 mg KOH/g o menos |
| Peróxidos | es de 5,0 meq/kg o menos |
| Humedad | es de 0,5 % o menos |
| Temperatura de llegada | está entre 20 y 30 °C |
| Espacio en el silo | el nivel está bajo 95 % y la carga no supera el 98 % |
| Alarmas del silo | no tiene alarma de temperatura |
| Mezcla de aceites | el silo está vacío o tiene el mismo tipo (excepción: receta especial de un cliente) |

### 3. Despacho (sale un camión)
Se elige el silo, la cantidad, el cliente y la dirección. El sistema revisa que haya aceite suficiente y descuenta primero **el más antiguo**.

### 4. El PLC
El PLC es el "cerebro" automático que ordena los pasos: posicionar el camión, conectar la manguera, abrir la válvula, encender la bomba, mover el aceite, cerrar y registrar. Aquí está simulado e incluye un botón de **parada de emergencia**.

### 5. Alarmas
El sistema avisa cuando un silo tiene:

- Nivel alto (95 % o más).
- Temperatura alta (más de 30 °C) o crítica (más de 60 °C).
- Temperatura baja (menos de 15 °C).

## ¿Qué hay en cada pestaña?

| Pestaña | Qué muestra o permite hacer |
|---|---|
| Recepción | Registrar la llegada de un camión |
| Despacho | Cargar un camión desde un silo |
| PLC | Ver los pasos y señales del proceso |
| Silos | Ver el detalle de cada silo y ajustar niveles a mano |
| Térmico | Controlar la temperatura con el serpentín (tubo que mantiene la temperatura) |
| Calidad | Ver los límites y los resultados de laboratorio |
| Trazabilidad | Saber qué lotes hay en cada silo |
| Historial | Ver gráficos de niveles y movimientos |
| Alarmas | Revisar y reconocer los avisos |
| Registro | Ver todas las recepciones y despachos |
| Datos | Importar, exportar y conectar con Google Sheets |
| Clientes | Guardar y administrar los datos de clientes |
| Diseño | Cambiar colores, ordenar pestañas y ver datos de diseño |

## Manejo de la información
- Los movimientos, niveles y clientes se **guardan en el navegador** que se está usando.
- El registro y la lista de clientes se pueden descargar en formato CSV (se abre en Excel).
- Se pueden importar movimientos desde archivos Excel, CSV, TSV, TXT o JSON.
- De forma opcional, las recepciones, despachos y alarmas se pueden enviar a **Google Sheets**.

## ¿Cómo se usa?
1. Entrar a este enlace: **https://cstuardo-arias.github.io/Oil_Center-/**
2. Esperar que cargue la vista 3D (necesita internet).
3. Registrar una recepción y ver cómo se llena el silo.

Botones útiles:

- **Demo / Tiempo real:** elige si la carga se ve rápida o a la velocidad real (120 toneladas por hora).
- **Presentar:** muestra un recorrido automático (crea movimientos de ejemplo que quedan en el registro).
- **Reiniciar:** vacía los silos y borra los registros. Úsalo con cuidado.

## ¿Con qué está hecho?
HTML, CSS y JavaScript en un solo archivo, usando la librería Three.js para los gráficos 3D.

## Resumen
Oil Center reúne en una sola pantalla el recorrido del aceite: **llega, se revisa, se almacena, se controla y se despacha**, dejando registro de cada movimiento.
