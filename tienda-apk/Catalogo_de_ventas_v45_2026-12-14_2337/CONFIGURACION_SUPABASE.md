# Configuración de Supabase (sin cambios en v41)
- Proyecto `catalogo` (sa-east-1). Tabla central `store_docs(store_id,key,data,updated_at)` con RLS; funciones SECURITY DEFINER: is_store_member, store_active, is_platform_admin, get_wholesale_secret, delete_my_customer_data, track_event, track_doc, track_load, platform_usage. Trigger anti-spam en `reports`.
- Fotos: bucket de Storage `store-media`. Las fotos importadas desde Excel se suben ahí.
- Authentication > URL Configuration: Redirect URLs con TODAS las direcciones (GitHub Pages y Netlify).
- Plan gratuito: se pausa tras 1 semana sin uso. Recomendado Pro antes del primer cliente pagando.
