# guatai-web

Páginas web de Guata'i, publicadas con GitHub Pages:

- `comercio/` — portal para comercios adheridos: validar canjes (QR o código) y ver sus números por mes.
- `panel/` — panel central de administración: usuarios, comercios, premios, canjes y reglas.

Usan la clave **pública** (publishable) de Supabase; la seguridad la dan las políticas RLS y las funciones de la base.
Nunca poner aquí la clave `service_role` / `secret`.
