# 🛠️ Arquitectura de ConectaBarrio

Buscamos una tecnología que no excluya a nadie. La arquitectura debe ser **ligera** (para teléfonos viejos) y **rápida** (para consultas al paso).

## 🏗️ El Modelo "Cerca de Casa"

La estructura se divide en tres capas simplificadas:

### 1. El Tablón (Frontend)
* **Tecnología sugerida:** React o Vue.js (PWA - Progressive Web App).
* **Por qué:** Queremos que el vecino pueda instalar un acceso directo en su celular sin pasar por la App Store, ahorrando espacio y datos.
* **Prioridad:** Carga instantánea de imágenes de oficios.

### 2. El Mensajero (API/Backend)
* **Tecnología:** Node.js con Express.
* **Misión:** Filtrar las ofertas por **Código Postal** o geolocalización de máximo 5km. No consultamos bases de datos globales si no es necesario.

### 3. El Archivo del Barrio (Base de Datos)
* **Tecnología:** PostgreSQL o MongoDB.
* **Estructura de Datos:**
    * `Vecino`: Nombre, Oficio, Zona, Reputación local.
    * `Anuncio`: Título simple, Pago sugerido (o "a convenir"), Duración.

---

## 🛰️ El Algoritmo de Cercanía
No usamos cálculos complejos de tráfico. Usamos un **Radio de Confianza**:
1. **Nivel 1:** Misma manzana/cuadra.
2. **Nivel 2:** Hasta 15 minutos caminando.
3. **Nivel 3:** Todo el barrio/sector.

> [!NOTE]
> **Privacidad por diseño:** Nunca guardamos la ubicación exacta con GPS en tiempo real, solo el centro de la zona donde el vecino ofrece sus servicios.