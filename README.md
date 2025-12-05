# 🏷️ Label-Monalisa: Impresor de Etiquetas

Aplicación de utilidad de escritorio y móvil desarrollada con **Kalipso Studio** para la captura rápida de datos de productos (Fabricación, Lote, Vto., etc.) y la impresión directa de etiquetas.

## ⚙️ Funcionalidades de la Aplicación

La aplicación permite la interacción con los siguientes campos:

* **Entrada de Datos:** Fabricación, Fecha Vto., Lote, URL y Cantidad.
* **Selección de Impresora:** Permite seleccionar la impresora configurada en el sistema (incluyendo modelos Zebra).
* **Tipo de Etiqueta:** Selector para elegir el formato o plantilla de etiqueta (ej. Option1).
* **Botón Imprimir:** Inicia el trabajo de impresión.

---

## 🛠️ Requisitos de Conectividad y Entrada de Datos

La aplicación opera con los siguientes requerimientos, siendo el principal la conectividad a la impresora.

### 1. Requisitos de Conectividad (Operacional)

El dispositivo que ejecuta la aplicación (Zebra, smartphone) debe cumplir estrictamente con este requisito para imprimir:

* **Conexión a la Red Local (LAN/Wi-Fi):** El dispositivo **debe estar en la misma red local** que la impresora de etiquetas para garantizar la comunicación y el envío del trabajo de impresión.

### 2. Comportamiento del Escáner/Cámara

La interfaz se adapta automáticamente a las capacidades del hardware del dispositivo para la entrada de datos:

| Dispositivo de Ejecución | Entrada de Datos (Campo) | Método de Uso |
| :--- | :--- | :--- |
| **Terminales Industriales (Zebra, Honeywell, etc.)** | **Usa el escáner incorporado.** El ícono de la cámara **NO SE MUESTRA**. | Posicione el cursor en el campo deseado (ej. Lote) y dispare el escáner físico del dispositivo. |
| **Smartphones/Tablets (Android, iOS)** | **Usa la cámara del dispositivo.** El ícono de la cámara **SÍ SE MUESTRA**. | Toque el ícono de la cámara junto al campo para abrir la cámara y escanear un código. |

---
