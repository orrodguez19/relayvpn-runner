# RelayVPN Runner

Repo **público** que corre la infraestructura de RelayVPN: GitHub da
minutos ilimitados de Actions a los repos públicos, así que aquí viven los
workflows y el código PRIVADO se clona al vuelo con un token guardado en
secrets. **En este repo no hay código ni secretos en claro.**

## Los tres repos

| Repo | Visibilidad | Contenido |
| --- | --- | --- |
| `relayvpn-servidor` | privado | Servidor Go v7.1 TurnVPN + cliente de escritorio + DESPLIEGUE.md |
| `relayvpn-apk` | privado | Cliente Android (Flutter) v2.8.0 privado: números fijos, keystore |
| `relayvpn-runner` (este) | público | Workflows: rotación del servidor + build de la APK |

## Workflows

### `servidor.yml` — el servidor con rotación cada 5,5 h

1. Clona `relayvpn-servidor` con el PAT (`GH_PAT`).
2. Compila y arranca `rtcvpn-server` con los números fijos del dueño.
3. El job corre 5 h 28 min (GitHub corta los jobs a las 6 h) y al acabar
   se relanza solo → ciclo de ~5,5 h. `concurrency` garantiza que solo
   exista UN servidor a la vez.
4. Cron cada 6 h como red de seguridad + commit vacío semanal para que
   GitHub no desactive los cron a los 60 días.

**Aviso**: GitHub no ofrece Actions como hosting perpetuo. El dueño
conoce y acepta el riesgo. Para 24/7 serio: VPS (ver DESPLIEGUE.md).

### `apk.yml` — compila la APK privada

Clona `relayvpn-apk`, corre las pruebas del núcleo Kotlin (incluida la
interoperabilidad de claves APK↔servidor), compila la APK universal
firmada con el keystore del repo privado y la sube como artefacto
`relayvpn-apk-privada`.

## Secrets (Settings → Secrets and variables → Actions)

| Secret | Qué es |
| --- | --- |
| `GH_PAT` | Token (scope `repo`) para clonar los dos repos privados |
| `RTCVPN_KEY` | Semilla base64 de la clave de señalización (ver DESPLIEGUE.md del repo privado) |
| `RTCVPN_TURN_SERVERS` | TURN de datos, p. ej. `turn.cloudflare.com:3478` |
| `RTCVPN_TURN_USER` / `RTCVPN_TURN_PASS` | Credenciales TURN estáticas |
| `RTCVPN_TURN_SECRET` | (alternativa) secreto REST estilo coturn |

## El TURN (plano de datos)

El TURN de toDus/XETID (152.207.206.86:3478) **solo se alcanza desde
dentro de Cuba**, así que el servidor en Actions necesita un TURN
internacional. Recomendado (dic 2026): **Cloudflare Realtime TURN** —
`turn.cloudflare.com:3478` (UDP y TCP), 1 TB/mes gratis, cuenta sin
tarjeta. Alternativas: ExpressTurn (1 TB/mes gratis, alta con email) o
Metered/OpenRelay (20 GB/mes). Una vez tengas usuario y contraseña,
ponlos en `RTCVPN_TURN_USER`/`RTCVPN_TURN_PASS` — en el siguiente ciclo
de 5,5 h el túnel queda vivo.
