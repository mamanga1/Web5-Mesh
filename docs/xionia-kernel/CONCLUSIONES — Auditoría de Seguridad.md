# CONCLUSIONES — Auditoría de Seguridad, "Jaula de Faraday" y Evidencia Pública de `xionia-kernel` (Base `94b140e`)

**Fecha:** 7 de diciembre de 2026  
**Alcance:** Análisis consolidado de los 6 artefactos de producción de la base congelada `94b140ec9ec514ed0050360944949c8da100bd96` sometidos a **Hybrid Analysis / CrowdStrike Falcon Sandbox**.

---

## 1. Mapa Consolidado de los 6 Artefactos Analizados

| Artefacto | Plataforma | Tamaño | SHA-256 | Motores AV | CrowdStrike Falcon | Score Sandbox | Entorno Ejecutado |
|---|---|---|---|---|---|---|---|
| `Saso-Lite-1.8.apk` | Android | 23.75 MB | `19c6d15c344ca2c2a3d448a8530d1cea33f4422253a152bc5f79be31140679e6` | **0 / 23** | — | `51/100` (estático) | Android Static Analysis |
| `Saso-2.2.0-opucodec.apk` | Android | 23.83 MB | `6c7e106af3dab14e7aa6aa3ff421334c8807811bae3294be61023a0d62e86ee1` | **0 / 26** | — | `51/100` (estático) | Android Static Analysis |
| `derinkuyu-linux-amd64` | Linux x86_64 | 10.14 MB | `58c77f474f7c8b81a9fd6782ba82037116ce1124929bff5f6d4d7249ae749119` | **0 / 27** | **Clean** | `35/100` (dinámico) | Ubuntu 24.04 (64-bit) |
| `derinkuyu-linux-arm64` | Linux ARM64 | 9.31 MB | `3088a8d92ef9374c742f24c61e6a3e43c8466932a59d33aecdd31ad4fe49b3ed` | **0 / 25** | **Clean** | **`0/100` (Clean)** | Análisis estático |
| `faro-server-linux-amd64` | Linux x86_64 | 7.29 MB | `43d5e51e4f08f169e10936e3a70a600569d0c8aee4920a7eb688d26388180931` | **0 / 27** | **Clean** | `35/100` (dinámico) | Ubuntu 24.04 (64-bit) |
| `faro-server-linux-arm64` | Linux ARM64 | 6.75 MB | `128aa9fb6d60a4995fbb1c4ab8e3a0fb014733f1b18c325b91df132f106bbc0b` | **0 / 25** | **Clean** | **`0/100` (Clean)** | Análisis estático |

**Lectura inmediata de la tabla:**
- **0% de detecciones antivirus** en los 6 binarios frente a 23–27 motores comerciales (`Bitdefender`, `ESET`, `Sophos`, `SentinelOne`, `ClamAV`, `Avira`, `Trellix`, `CrowdStrike`, etc.).
- **0 amenazas** en los archivos internos extraídos de ambos APKs (`classes.dex`, `libxionia.so`, `libflutter.so`, `libapp.so`, certificados y recursos).
- Los puntajes distintos (`0/100`, `35/100`, `51/100`) **no reflejan diferencias de seguridad**, sino diferencias de entorno: en `arm64` el sandbox solo hizo análisis estático (`0/100 Clean`), en `amd64` ejecutó el binario en vivo en Ubuntu (`35/100` por syscalls del runtime de Go + tráfico UDP legítimo), y en Android aplicó reglas heurísticas estáticas sobre permisos sin Google FCM (`51/100`).

---

## 2. ¿Por qué NO aparece Criptografía Poscuántica (PQ) en las detecciones?

Llama la atención que YARA detecte `ChaCha20`, `AES` y `DES`, pero no reporte `ML-KEM-768` ni `ML-DSA-65`. La explicación técnica tiene dos niveles exactos:

### A. Binarios donde PQ no está presente por diseño
1. **`faro-server` (`amd64` y `arm64`):** El Faro **no participa en el cifrado de sesiones ni maneja PQ**. Es un casamentero amnésico que verifica únicamente la firma `Ed25519` del `Gate` y reenvía blobs opacos (`ICE_INFO` y `RELAY`). *(La cadena `kem_id` que aparece en el reporte de `faro-server-linux-arm64` pertenece a tablas internas de TLS 1.3 de la stdlib `crypto/tls` de Go, no a `pkg/pq`).*
2. **APKs Android (`Saso-Lite-1.8.apk` y `Saso-2.2.0-opucodec.apk`):** En la base `94b140e`, las aplicaciones móviles están compiladas **sin PQ a propósito** (hablan `Noise IK` clásico con nodos PQ para mantener compatibilidad sin fragmentar la red).

### B. En `derinkuyu` (que SÍ lleva PQ): por qué YARA no la etiqueta
`derinkuyu` sí compila `pkg/pq` (`crypto/mlkem` ML-KEM-768 FIPS 203 y `crypto/mldsa` ML-DSA-65 FIPS 204), pero no salta en las reglas de Hybrid Analysis por tres motivos concretos:
1. **Reglas YARA clásicas desactualizadas respecto a FIPS 203/204:** Los escáneres públicos buscan tablas de constantes clásicas muy conocidas (S-boxes de `DES`/`AES`, constantes de `ChaCha20` o OIDs de `RSA`/`ECDSA`). La implementación pura en Go (`crypto/mlkem` / `crypto/mldsa`) opera con aritmética modular polinomial (NTT) sin tablas S-box clásicas ni dependencias externas tipo `liboqs`, por lo que las reglas YARA genéricas aún no tienen firma popular para ella.
2. **Compilación *stripped* (`-ldflags="-s -w"`):** Se eliminaron los nombres de símbolos internos (`crypto/mlkem.Decapsulate`, etc.) para reducir tamaño en binarios portables.
3. **Ejecución en vivo aislada (sin par en ACL):** Cuando `derinkuyu-linux-amd64` corrió dentro de la VM de Ubuntu, no tenía ningún peer en su `acl.json` con el cual negociar un handshake `IKpsk2` (solo pudo enviar el `ANNOUNCE` inicial al Faro).

**La prueba de que PQ SÍ está compilada dentro de `derinkuyu` aparece igualmente en el reporte:** en la sección `Informative` de `derinkuyu-linux-arm64`, el volcado de strings literales capturó exactamente las cadenas de `pkg/pq` y `pkg/session`:
- `"creando handshake Noise IKpsk2: %w"`
- `"node.key corrupto: PrivKem len=%d (esperado %d)"`

---

## 3. ¿Estos informes fortalecen o debilitan a `xionia-kernel`?

**La respuesta técnica es categórica: lo fortalecen enormemente**, siempre y cuando se publiquen acompañados de su interpretación técnica y no solo como un enlace suelto con el número heurístico (`35/100` o `51/100`).

### A. Evidencia empírica de "Jaula de Faraday" y Cero Puertas Traseras
Lo más valioso de estos 6 informes no es solo el `0/27` de los antivirus, sino lo que **CrowdStrike Falcon Sandbox observó al ejecutar los binarios en vivo en Linux**:

1. **`faro-server-linux-amd64` — Amnesia y ceguera comprobadas por syscalls:**
   - **0 conexiones salientes:** El reporte en vivo no tiene sección `Contacted Hosts`. Demuestra que el Faro jamás "llama a casa", no reporta métricas, no consulta DNS externos ni contacta servidores ocultos.
   - **0 escrituras en disco:** El reporte en vivo no tiene sección `Files Written`. Todo el registro (`Gate` y `registry`) vive exclusivamente en memoria volátil (RAM).
2. **`derinkuyu-linux-amd64` — Superficie de red y disco mínima y exacta:**
   - **1 único host externo contactado:** En toda su ejecución en vivo, `Network Activity` registra exclusivamente `190.220.45.26:55123 (UDP, Argentina)` — el Faro semilla oficial. Cero consultas DNS ocultas, cero tráfico HTTP/HTTPS saliente, cero IPs de terceros.
   - **Endurecimiento automático en disco:** Las llamadas al sistema capturadas muestran que el nodo solo toca `/root/.xion/` (`node.key.tmp` → `node.key`, `pares-ice.json`, `history.txt`), limpia `/root/.xion/tun-sess` al arrancar y aplica `fchmodat` (`0600`) para proteger la clave privada.
   - **Ofuscación real en el cable:** El `PCAP Frame #1` capturado por el sandbox muestra el paquete inicial `ANNOUNCE` en base64/padding (`ImEKqRLPzTxBk3Az...`), sin ningún texto legible de usuario ni metadatos en claro.
3. **APKs Android (`Saso-Lite-1.8` y `Saso-2.2.0-opucodec`) — Cero rastreadores y cero permisos espía:**
   - **0 trackers:** No hay Firebase, Google Play Services, Google Analytics, Crashlytics ni SDKs publicitarios.
   - **Permisos acotados:** No existen `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `READ_CONTACTS`, `READ_SMS` ni `CALL_PHONE`. Los únicos permisos sensibles (`RECEIVE_BOOT_COMPLETED` y `RECORD_AUDIO`) son indispensables para funcionar **sin Google FCM** (reinicio del daemon tras reboot) y para el **PTT / VoIP** bajo acción del usuario.
4. **Trazabilidad fuente ↔ binario:**
   - El análisis de `faro-server-linux-amd64` extrajo directamente la huella de compilación incrustada en el ELF: `github.com/mamanga1/xionia-kernel/cmd/faro-server v0.0.0-20261204124823-94b140ec9ec5` (`94b140e`). Esto permite demostrar que el binario público corresponde al commit congelado de producción.

### B. ¿Qué puntos débiles o riesgos de percepción exponen estos informes? (Honestidad técnica)
Para no caer en triunfalismo ni dejar flancos abiertos ante un auditor exigente:

1. **Los carteles rojos heurísticos (`Verdict: Malicious 51/100` en APK y `Suspicious 35/100` en `amd64`):**
   - Si un usuario común abre el enlace de Hybrid Analysis sin explicación, ve la palabra `Malicious` arriba aunque abajo diga `0/26` antivirus.
   - **Mitigación:** Publicar siempre los informes completos junto a su explicación sección por sección (como los `.md` generados), destacando `0/23`, `0/26`, `0/27`, `0/25` y `CrowdStrike Falcon: Clean`.
2. **Certificado de firma `debug.keystore` en las APKs (`5670e08a...`):**
   - Hoy ambas APKs figuran firmadas con `~/.android/debug.keystore` (`SHA1withRSA`). Antes de escalar a distribución masiva / repo F-Droid propio, pasar a una keystore `release` (`RSA 4096` / `SHA256withRSA`) mejora la reputación frente a Play Protect y permite actualizaciones limpias sin reinstalar.
3. **Límite natural de un sandbox de 60 segundos:**
   - El sandbox ejecuta un solo nodo aislado (sin un par remoto en ACL ni conversación activa). Por eso no puede observar la **transición a `DIRECT`**, el **silencio total del Faro tras negociar `ICE`**, ni una sesión `XFER` / `remote` SSH completa.

---

## 4. Cómo cerrar la Demostración Pública Total (El Paquete Irrefutable)

Estos 6 informes de Hybrid Analysis cubren la mitad estática/unitaria ("el binario no tiene malware, ni trackers, ni `phone-home`"). Para completar la demostración ante clientes, empresas o gobiernos con la mitad dinámica multi-nodo ("la comunicación real cursa solo entre pares y el Faro solo señaliza"), el paquete público en `xionia.uk` se cierra con 3 pruebas reproducibles en vivo:

1. **Prueba del "Apagón del Faro":** dos nodos estableciendo túnel `DIRECT` (`derinkuyu` o `Sãso`), deteniendo el servicio `faro-server` en vivo (`systemctl stop faro`) y demostrando que el chat, `xfer`, `remote` y VoIP siguen funcionando sin interrupciones con el Faro apagado.
2. **Prueba en LAN sin salida a Internet:** dos nodos + un `faro-server` local en una red con acceso WAN bloqueado en firewall, verificando comunicación E2E completa sin depender de ningún servidor externo.
3. **Captura `.pcap` auditable (`tcpdump` / Wireshark):** mostrando en tráfico real que, tras el intercambio `ANNOUNCE` / `ICE_INFO`, el tráfico útil viaja únicamente `IP_A <-> IP_B` cifrado (`ChaCha20-Poly1305`) y el tráfico hacia el Faro cae a 0 bytes de datos de usuario.

---

## 5. Conclusión Final

Los 6 reportes de Hybrid Analysis / CrowdStrike Falcon Sandbox **validan independientemente los pilares de `xionia-kernel`**:
- **Cero detecciones antivirus** en toda la suite Android y Linux (`0/23`, `0/26`, `0/27`, `0/25`).
- **Cero conexiones ocultas y cero archivos residuales fuera de `~/.xion/`** comprobado en ejecución real.
- **Cifrado real (`ChaCha20`, `Noise IK/IKpsk2`, `PrivKem`) compilado en los binarios**, sin rastreadores ni permisos encubiertos.

Con la base `94b140e` congelada, los binarios verificados y la documentación alineada, `xionia-kernel` cuenta con evidencia técnica auditable para sostener tanto la distribución gratuita (`Sãso Lite 1.8`, `derinkuyu`, `faro-server` anónimo) como la futura escalada comercial (Registro de Identidad opt-in, Edge Faros y solapas Pro).