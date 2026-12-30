# Tomate 3000

Aplicación web responsive para gestionar 7 plantas de tomate con Supabase.

## Configuración
- Proyecto Supabase independiente: Tomate 360 (backend existente)
- Región: sa-east-1 (São Paulo)
- Tablas: grow_plants, grow_events, grow_tasks
- RLS activado y políticas por usuario
- La aplicación usa una publishable key; no contiene service_role ni secretos.

## Probar localmente
Ejecuta en esta carpeta: `python -m http.server 8080`
Luego visita `http://localhost:8080`.

## Publicar online
Sube `index.html` a un hosting estático HTTPS (Cloudflare Pages, Netlify o Vercel).
En Supabase Auth > URL Configuration, agrega el dominio de producción a Site URL y Redirect URLs.
En Authentication > Providers, habilita Email. El acceso usa enlace mágico por correo.

## Funciones
- Acceso por correo con enlace mágico
- Crea siete fichas iniciales (Tomate 1–7) para cada cuenta nueva
- Panel con resumen de riegos y fertilizaciones
- Registro de riego y fertilización Bio·Grow/Bio·Bloom/Top·Max
- Calculadora por litros preparados
- Tareas e historial
- Diseño adaptable a iPhone y computador

## Nota agronómica
Las dosis son un punto de partida conservador adaptado al cultivo; no son una prescripción oficial de BioBizz para tomate. El registro no reemplaza revisar la humedad del sustrato antes de regar.
