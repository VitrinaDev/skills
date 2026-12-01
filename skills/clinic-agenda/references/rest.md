# clinic-agenda over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `clinic_professionals_list` | `GET /clinic/professionals` | List the clinic's professionals | `clinic:read` |
| `clinic_services_list` | `GET /clinic/services` | List the clinic's services | `clinic:read` |
| `clinic_statuses_list` | `GET /clinic/statuses` | List the clinic's appointment statuses | `clinic:read` |
| `clinic_agenda_availability_list` | `GET /clinic/agenda/availability` | Free slots, from whichever engine owns this diary | `clinic:read` |
| `clinic_agenda_appointments_create` | `POST /clinic/agenda/appointments` | Book a cita in the diary Vitrina owns | `clinic:write` |
| `appointments_create` | `POST /appointments` | Book an appointment | `appointments:write` |
| `clinic_agenda_appointment_update` | `PATCH /clinic/agenda/appointments/{id}` | Move a cita | `clinic:write` |
| `appointment_cancel_create` | `POST /appointments/{id}/cancel` | Cancel an appointment (destructive: only on the person’s yes) | `appointments:delete` and `messages:send` |
| `appointment_update` | `PATCH /appointments/{id}` | Reschedule, reassign or close an appointment | `appointments:write` |
| `clinic_waitlist_demand_list` | `GET /clinic/waitlist/demand` | Who is waiting for an hour, per specialty | `clinic:read` |
| `clinic_professionals_create` | `POST /clinic/professionals` | Create a native professional | `clinic_admin:write` |
| `clinic_professional_update` | `PATCH /clinic/professionals/{id}` | Update a professional | `clinic_admin:write` |
| `clinic_professional_delete` | `DELETE /clinic/professionals/{id}` | Delete a native professional (destructive: only on the person’s yes) | `clinic_admin:write` |
| `clinic_services_create` | `POST /clinic/services` | Create a native service | `clinic_admin:write` |
| `clinic_service_update` | `PATCH /clinic/services/{id}` | Edit a native service (or activar/desactivar) | `clinic_admin:write` |
| `clinic_service_professionals_replace` | `PUT /clinic/services/{id}/professionals` | Set who may perform a prestación | `clinic_admin:write` |
| `clinic_service_categories_create` | `POST /clinic/service-categories` | Create a service category (find-or-create, native only) | `clinic_admin:write` |
| `clinic_lab_orders_create` | `POST /clinic/lab-orders` | Send work to a lab for a treatment | `clinic:write` |
| `clinic_lab_order_update` | `PATCH /clinic/lab-orders/{id}` | Move a lab order along, or correct it | `clinic:write` |
| `clinic_packs_purchase_consume_create` | `POST /clinic/packs/purchases/{id}/consume` | Consume one session | `clinic:write` |
| `clinic_packs_purchases_create` | `POST /clinic/packs/purchases` | Sell a pack to a patient | `clinic_money:write` |
| `appointment_types_create` | `POST /appointment-types` | Create an appointment type | `appointment_types:write` |
| `appointment_type_update` | `PATCH /appointment-types/{id}` | Edit an appointment type | `appointment_types:write` |
| `appointment_type_delete` | `DELETE /appointment-types/{id}` | Delete an appointment type (destructive: only on the person’s yes) | `appointment_types:write` |
| `appointments_config_replace` | `PUT /appointments/config` | Create or update the scheduling configuration | `schedule_config:write` |
| `clinic_professional_get` | `GET /clinic/professionals/{id}` | Get one clinic professional | `clinic:read` |
| `appointments_list` | `GET /appointments` | List appointments | `appointments:read` |
| `appointment_types_list` | `GET /appointment-types` | List appointment types | `appointment_types:read` |
| `clinic_agenda_feed_list` | `GET /clinic/agenda/feed` | Agenda for a window, any engine, by professional and branch | `clinic:read` |
| `clinic_lab_orders_list` | `GET /clinic/lab-orders` | List lab orders | `clinic:read` |
| `clinic_packs_list` | `GET /clinic/packs` | List pack definitions (the catalog) | `clinic:read` |
| `clinic_patient_packs_list` | `GET /clinic/patients/{id}/packs` | A patient's pack balances | `clinic:read` |
| `clinic_insights_comercial_list` | `GET /clinic/insights/comercial` | Commercial numbers: presupuesto acceptance, cierres, cash, botados | `clinic_money:read` or `clinic_insights:read` |
| `clinic_insights_resultados_list` | `GET /clinic/insights/resultados` | «Tu agenda con Vitrina»: what the AI did for the diary | `clinic:read` |
| `clinic_insights_resultados_people_list` | `GET /clinic/insights/resultados/people` | «Tu agenda con Vitrina»: the patients behind a count | `clinic:read` |
| `clinic_booking_drafts_list` | `GET /clinic/booking-drafts` | Abandoned bookings: what patients left on the details step | `clinic:read` and `contacts:read` |
