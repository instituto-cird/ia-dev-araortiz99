# Lab 1 · Decisión de ruteo para LegacyPay

**Elegiría nube-grande para clasificar este lote.** Acertó los 20 reclamos con el menor consumo de tokens. Si el requisito principal fuera responder rápido, evaluaría nube-chico con revisión de casos dudosos.

## 1. Tabla de resultados

| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 21129 | 122.9 | 0.0 |
| nube-chico | 19/20 | 0 | 17806 | 58.1 | 0.0 |
| nube-grande | 20/20 | 0 | 6096 | 101.5 | 0.0 |

## 2. Gráfico

![Aciertos frente al consumo de tokens](resultados/grafico.svg)

## 3. Lectura del gráfico

Nube-grande queda arriba a la izquierda con 100 % de aciertos y 6.096 tokens frente a 95 % y 17.806 del chico, aunque tarda 43,4 s más en total. Frente a la cascada conserva los 20 aciertos, ahorra 15.033 tokens (71,1 %) y reduce el tiempo acumulado en 21,4 s. Los tres costos estimados son USD 0 con las tarifas gratuitas del kit, así que la ventaja medida es de consumo y no de dinero.

## 4. Casos importantes

Los [20 reclamos](reclamos.csv) produjeron una sola discrepancia de categoría y varias diferencias de confianza. Comparé [chico](resultados/nube-chico.csv), [grande](resultados/nube-grande.csv) y [cascada](resultados/cascada-armada.csv) por ID.

- **R19 · Diferencia de categoría.** «¿Puedo pedir un reembolso si el comercio cerró y no responde?» pregunta por la posibilidad de iniciar el trámite. El chico eligió reembolso_pendiente con confianza baja, aunque el texto no menciona una devolución ya solicitada. El grande acertó con consulta y confianza alta. La cascada corrigió el error con 2.096 tokens y 8,40 s frente a 228 tokens y 3,16 s del grande directo.
- **R18 · Diferencia de confianza.** La app informa rechazo, el comercio confirma recepción y la cuenta registra el débito. Ambos acertaron con error_tecnico por la contradicción entre estados de un mismo pago. El chico declaró confianza baja y el grande alta. Escalar elevó el tiempo de 8,45 a 28,13 s sin cambiar la etiqueta. Para resolver el reclamo habría que conciliar los registros antes de recomendar repetir el pago.
- **R17 y R20 · Ambigüedad persistente.** Ambos modelos mantuvieron confianza baja en los dos casos. En R17 la tarjeta adicional deja abierta la autoría del cargo. En R20 dos compras similares podrían explicar los dos cargos. Las etiquetas correctas sirven para derivar la revisión, sin confirmar fraude ni autorizar una devolución.

## 5. Regla de ruteo propuesta

| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|---|---|---|---|---|
| Clasificación inicial | nube-grande | 20/20, 0 inválidas y 6.096 tokens | Usar texto anonimizado y proveedores autorizados. Excluir números de tarjeta e identificadores. | Si falta JSON válido, hay confianza baja o se contradicen los estados, derivar a revisión humana. |
| Preclasificación urgente y reversible | nube-chico | 58,1 s para 20 casos frente a 101,5 s del grande | Minimizar datos y evitar respuestas automáticas que prometan dinero. | Ante baja confianza o duda entre consulta y trámite iniciado, consultar al grande. |
| Revisar cargos desconocidos o duplicados | nube-grande con revisión humana | En R17 y R20 persistió la duda tras escalar en 2/2 casos. | Conservar el detalle transaccional en el sistema interno. | Verificar titularidad y movimientos antes de bloquear o devolver. |

## 6. Lo que el chequeo no verifica

No hubo errores con confianza alta. El chico acertó 11/11 de esas respuestas y el grande 18/18. El único error, R19, tuvo confianza baja. La cascada escaló 9/20 casos (45 %) y solo cambió 1/9 etiquetas. Una respuesta válida y segura todavía podría interpretar mal la intención del cliente.

**Chequeo propuesto.** Para aceptar reembolso_pendiente, exigir evidencia de un trámite iniciado y de un abono aún ausente. Si el texto solo pregunta por requisitos, marcar una posible consulta y revisar la discrepancia. Probar la regla con R19 como caso negativo y R16 como positivo, donde el comercio afirma que ya emitió la devolución hace diez días. Medir errores y derivaciones en ejemplos nuevos antes de adoptarla.

## 7. Alcance y reproducibilidad

Se ejecutaron los dos modelos gratuitos de [modelos.toml](modelos.toml) con pausa de 8 s. La terminal registró tres reintentos por HTTP 429 en la corrida completa del chico. La cascada se reconstruyó con --desde-resultados, suponiendo las mismas respuestas y sumando las llamadas que habría requerido cada caso. Los segundos de la tabla son acumulados por reclamo, no la duración de la sesión. Un lote ficticio de 20 ejemplos y una ejecución por modelo no permiten estimar la tasa de error en producción.
