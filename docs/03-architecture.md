# 03 — Arquitectura técnica

> Versión 0.1. Todo lo de esta tabla es **Propuesta** salvo que `08-decisions-and-open-questions.md` diga *Confirmada*.

| Componente | Propuesta actual |
| --- | --- |
| Web del comercio | Next.js |
| App del repartidor | Expo / React Native |
| Seguimiento del cliente | Next.js |
| Base de datos | Supabase PostgreSQL |
| Autenticación y permisos | Supabase Auth + RLS |
| Tiempo real | Supabase Realtime |
| WhatsApp | Adaptador; Evolution API como candidata prioritaria del prototipo, Meta Cloud API potencial |
| Cache y acumulación | Redis |
| Jobs y debounce | BullMQ |
| IA | Transcripción e interpretación con revisión humana |
| Mapas | Proveedor a evaluar (mapas, rutas, geocodificación) |

## Diagrama (lógico)

```text
Cliente (WhatsApp)
      │
      ▼
[Proveedor WhatsApp] ──webhook──▶ [API: valida firma + encola]
                                        │
                                        ▼
                                  [Redis / BullMQ]  (acumulación, debounce, jobs)
                                        │
                                        ▼
                         [Worker: transcribe, interpreta → borrador]
                                        │
                                        ▼
                              [Supabase PostgreSQL]  ◀── fuente de verdad
                                   │          │
                         Realtime  │          │ RLS
                                   ▼          ▼
                     Panel comercio (Next.js)   App repartidor (Expo)
                                   │
                                   ▼
                     Seguimiento cliente (Next.js, token)
```

## Reglas

1. **Webhook liviano:** solo valida autenticidad, persiste/encola y responde. No procesa.
2. **PostgreSQL es la fuente de verdad.** Los mensajes originales se guardan en PostgreSQL; Redis agrupa los mensajes entrantes antes de procesarlos (enfoque provisional, D-06). Redis es cache y cola; perder Redis no debe perder pedidos confirmados.
3. **Aislamiento entre comercios:** toda tabla operativa lleva `merchant_id` (o relación de acceso explícita) y RLS activa. Mensajes de distintos comercios nunca se mezclan.
4. **Adaptador de WhatsApp:** el dominio no depende de un proveedor concreto; Evolution API y Meta Cloud API entran detrás de la misma interfaz.
5. **Idempotencia:** cada mensaje entrante tiene id externo único; reprocesarlo no crea duplicados.
6. **Pedido y entrega** son entidades con estados separados.
7. **Secretos** solo por variables de entorno.

## A validar con prueba antes de fijar

- Evolution API en entorno comercial.
- Comportamiento de Redis/BullMQ con mensajes reales (debounce, reintentos).
- GPS en segundo plano en dispositivos reales.
