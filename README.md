# Proyecto integrador · Grupo 6 · Cooperativa de Ahorros

Maestría en Inteligencia Artificial y Data Science para la Transformación de Negocios (MIADAS) · UMSA, Postgrado en Informática
Módulo: Preparación, Recopilación y Análisis Exploratorio de Datos · Docente: M.Sc. Marcelo Pinto Macedo

## Integrantes
- Rayssa Aguirre
- Marcelo De La Quintana
- Nancy Illanes Castillo
- Franklin Fernando Poma Limachi

## Conjunto de datos
Caso «Cooperativa de Ahorros» de [Clases Personales](https://clasespersonales.com/bcr.html), material de práctica publicado para descarga libre. Son cinco archivos CSV que el notebook lee directamente por URL, así que no hace falta descargarlos:

| Tabla | Registros | Contenido |
|---|---|---|
| movimientos | 4 001 | transacciones de 2023 (cuenta, monto, fecha) |
| cuentas | 1 000 | cuenta, carnet del titular y fecha de apertura |
| clientes | 654 | carnet, nombres, profesión y departamento |
| profesiones | 6 | catálogo de profesiones |
| departamentos | 9 | catálogo de departamentos |

## Pregunta de negocio
¿Qué perfil de cliente (departamento, profesión, antigüedad y número de cuentas) concentra la actividad de la cooperativa, y la presencia en cada departamento guarda relación con su población?

**Respuesta corta:** la actividad la concentran los clientes con más de una cuenta (34,4 % de los clientes y 57,1 % del monto). Departamento, profesión y antigüedad no muestran diferencias significativas. La relación con la población queda pendiente porque no integramos los datos del INE.

## Contenido del repositorio
| Archivo | Qué es |
|---|---|
| `Grupo6_Proyecto_Final.ipynb` | Notebook final: carga, tipos y escalas, muestreo, integración, limpieza con registro de decisiones, análisis exploratorio, reporte de calidad ISO/IEC 25012 y conclusiones |
| `Grupo6_Avance1.ipynb` | Avance 1 (plantilla espejo de las sesiones 1 a 3), tal como se entregó |
| `Grupo6_Presentacion.pptx` | Presentación para la exposición (9 diapositivas) |
| `Grupo6_Reporte_Calidad_Datos.pdf` | Reporte de calidad de los datos según ISO/IEC 25012, con el registro de decisiones de limpieza |
| `figuras/` | Gráficos generados por el notebook |

## Cómo ejecutarlo
Abrir `Grupo6_Proyecto_Final.ipynb` en Google Colab o Jupyter y ejecutar todas las celdas en orden. Necesita `pandas`, `matplotlib` y `scipy`, que ya vienen en Colab.

## Uso de IA generativa
Usamos Claude (Anthropic) como apoyo para revisar el notebook contra el caso guiado, la redacción, parte del código y la presentación. El grupo revisó y validó los resultados.
