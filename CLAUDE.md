# lugares-riesgo-end — Vigilantes Online (frontend)

Frontend de la app de seguridad ciudadana. Requiere el backend `lugares-riesgo` corriendo. Ver `BITACORA.md` para historial de sesiones.

## Stack
- React 18 + Vite
- Redux Toolkit (slices: auth, ui, lugares, emergencias, serenos, alertas)
- React Router DOM (`HashRouter`, rutas separadas por rol)
- Mapbox GL (mapas/geolocalización)
- Socket.IO Client (tiempo real)
- Axios (interceptor de token `x-token`)
- UI: React-Bootstrap + MUI + PrimeReact + SweetAlert2
- Yarn (usa `yarn.lock`, no mezclar con npm)

## Estructura
```
src/
├── api/            # cliente Axios
├── auth/           # login, registro
├── citizen/{admin,serene,users}/  # paneles por rol
├── context/        # contexto Socket.IO
├── hooks/          # auth, mapbox, sockets, formularios
├── router/         # enrutador raíz según autenticación
├── store/          # slices Redux
└── validator/      # validaciones por módulo
```

## Roles
| Rol | Valor en BD | Acceso |
|---|---|---|
| Admin | `admin` | usuarios, serenos, lugares de riesgo, emergencias, info |
| Ciudadano | `ciuda` | denuncias, emergencias, info, críticas |
| Sereno | `serene` | atención de alertas, perfil |

## Puesta en marcha
```
yarn install
yarn dev
```
Variables de entorno: `VITE_APP_BASE_URL`, `VITE_APP_TOKEN` (Mapbox).

## Proyecto hermano
`lugares-riesgo` es el backend que consume.
