# Calculadora HTTP/HTTPS en IBM App Connect Enterprise v13

> **Nivel:** Principiante  
> **Producto:** IBM App Connect Enterprise 13  
> **Objetivo:** Crear un servicio REST que recibe dos números y un operador aritmético, realiza el cálculo en ESQL y devuelve el resultado en JSON. El servicio se expone en HTTPS usando un certificado de prueba generado con OpenSSL.

---

## Tabla de contenido

1. [Fase 1 — Preparación del entorno](#fase-1--preparación-del-entorno)
   - [Paso 1 — Verificar instalación de IBM ACE v13 y abrir el Toolkit](#paso-1--verificar-instalación-de-ibm-ace-v13-y-abrir-el-toolkit)
   - [Paso 2 — Crear un Integration Server de prueba local](#paso-2--crear-un-integration-server-de-prueba-local)
2. [Fase 2 — Certificado de prueba con OpenSSL](#fase-2--certificado-de-prueba-con-openssl)
   - [Paso 3 — Generar la clave privada y el certificado auto-firmado](#paso-3--generar-la-clave-privada-y-el-certificado-auto-firmado)
   - [Paso 4 — Crear el almacén de claves PKCS#12 para ACE](#paso-4--crear-el-almacén-de-claves-pkcs12-para-ace)
   - [Paso 5 — Configurar HTTPS en el Integration Server](#paso-5--configurar-https-en-el-integration-server)
3. [Fase 3 — Proyecto en el ACE Toolkit](#fase-3--proyecto-en-el-ace-toolkit)
   - [Paso 6 — Crear la Application en el ACE Toolkit](#paso-6--crear-la-application-en-el-ace-toolkit)
   - [Paso 7 — Crear el Message Flow (CalculadoraFlow.msgflow)](#paso-7--crear-el-message-flow-calculadoraflowmsgflow)
4. [Fase 4 — Lógica de negocio en ESQL](#fase-4--lógica-de-negocio-en-esql)
   - [Paso 8 — Crear el archivo ESQL (Calculadora_Compute.esql)](#paso-8--crear-el-archivo-esql-calculadora_computeesql)
   - [Paso 9 — Vincular el módulo ESQL al nodo Compute](#paso-9--vincular-el-módulo-esql-al-nodo-compute)
5. [Fase 5 — Despliegue y prueba](#fase-5--despliegue-y-prueba)
   - [Paso 10 — Desplegar la aplicación en el Integration Server](#paso-10--desplegar-la-aplicación-en-el-integration-server)
   - [Paso 11 — Probar el servicio HTTP (puerto 7800)](#paso-11--probar-el-servicio-http-puerto-7800)
   - [Paso 12 — Probar el servicio HTTPS (puerto 7843)](#paso-12--probar-el-servicio-https-puerto-7843)
6. [Fase 6 — Referencia rápida](#fase-6--referencia-rápida)
   - [Paso 13 — Contrato de la API: request y response JSON](#paso-13--contrato-de-la-api-request-y-response-json)
   - [Paso 14 — Resumen de archivos creados en el proyecto](#paso-14--resumen-de-archivos-creados-en-el-proyecto)

---

## Fase 1 — Preparación del entorno

### Paso 1 — Verificar instalación de IBM ACE v13 y abrir el Toolkit

Confirma que IBM App Connect Enterprise v13 está instalado en tu máquina. En Linux el directorio de instalación suele ser `/opt/ibm/ace-13.x.x.x`.

```bash
aceenv          # carga las variables de entorno de ACE
mqsiprofile     # alternativa en instalaciones tradicionales
ace version     # debe mostrar 13.x.x.x
```

Abre el **ACE Toolkit** desde el menú de inicio o ejecutando:

```bash
/opt/ibm/ace-13.x.x.x/ace toolkit
```

> **Nota:** Si es la primera vez, acepta el directorio de workspace predeterminado o crea uno dedicado, por ejemplo `~/ace-workspace`.

---

### Paso 2 — Crear un Integration Server de prueba local

Necesitas un Integration Server para desplegar y probar el flujo. Crea uno desde la terminal:

```bash
IntegrationServer --name IS_Calculadora \
  --work-dir ~/ace-work/IS_Calculadora \
  --admin-rest-api 7600 \
  --http-port-number 7800 \
  --https-port-number 7843
```

O desde el Toolkit: **Window → Preferences → Integration Servers → Add**. Usa los mismos puertos.

> **Nota:** El puerto HTTPS 7843 es el que usaremos más adelante. Puedes cambiarlo; recuérdalo para los pasos de configuración SSL.

---

## Fase 2 — Certificado de prueba con OpenSSL

### Paso 3 — Generar la clave privada y el certificado auto-firmado

Crea un directorio para los certificados y genera un par clave/certificado con OpenSSL:

```bash
mkdir -p ~/ace-certs && cd ~/ace-certs

# 1. Generar clave privada RSA de 2048 bits
openssl genrsa -out server.key 2048

# 2. Generar certificado auto-firmado (válido 365 días)
openssl req -new -x509 -days 365 \
  -key server.key \
  -out server.crt \
  -subj "/C=MX/ST=CDMX/L=CiudadDeMexico/O=MiEmpresa/CN=localhost"
```

Deberías ver dos archivos: `server.key` y `server.crt`.

---

### Paso 4 — Crear el almacén de claves PKCS#12 para ACE

ACE requiere el certificado en formato PKCS#12 (`.p12`). Convierte los archivos generados:

```bash
openssl pkcs12 -export \
  -in server.crt \
  -inkey server.key \
  -out server.p12 \
  -name "calculadora-cert" \
  -passout pass:cambiar123
```

> ⚠️ **Atención:** Recuerda la contraseña (`cambiar123` es solo un ejemplo). La necesitarás al configurar el Integration Server.

Verifica el contenido del almacén:

```bash
openssl pkcs12 -info -in server.p12 -passin pass:cambiar123 -noout
```

---

### Paso 5 — Configurar HTTPS en el Integration Server

Edita el archivo `server.conf.yaml` del Integration Server (ubicado en `~/ace-work/IS_Calculadora/config/`) y agrega la sección `ResourceManagers.HTTPSConnector`:

```yaml
ResourceManagers:
  HTTPSConnector:
    ListenerPort: 7843
    KeystoreFile: /home/tu-usuario/ace-certs/server.p12
    KeystorePassword: cambiar123
    KeystoreType: PKCS12
```

> **Nota:** Reemplaza `/home/tu-usuario` con tu ruta real. Puedes verificar el archivo con `cat ~/ace-work/IS_Calculadora/config/server.conf.yaml`.

Reinicia el Integration Server para aplicar los cambios:

```bash
IntegrationServer --name IS_Calculadora --stop
IntegrationServer --name IS_Calculadora \
  --work-dir ~/ace-work/IS_Calculadora \
  --admin-rest-api 7600 \
  --https-port-number 7843
```

---

## Fase 3 — Proyecto en el ACE Toolkit

### Paso 6 — Crear la Application en el ACE Toolkit

En el Toolkit: **File → New → Application**. Rellena el formulario:

- **Application name:** `CalculadoraApp`
- Deja marcada la opción *Use default location*
- Haz clic en **Finish**

El Toolkit crea automáticamente la estructura del proyecto con los archivos `.project`, `.settings/` y `application.descriptor`.

> **Nota:** La aplicación aparece en la vista **Application Development** (lado izquierdo).

---

### Paso 7 — Crear el Message Flow (CalculadoraFlow.msgflow)

Dentro de `CalculadoraApp`: clic derecho → **New → Message Flow**. Nombre: `CalculadoraFlow`. Haz clic en **Finish**.

En el editor de flujo agrega los siguientes nodos desde la paleta y conéctalos en orden:

1. **HTTP Input** — panel *HTTP* de la paleta
2. **Compute** — panel *Transformation*
3. **HTTP Reply** — panel *HTTP*

Conecta las terminales:

- `HTTPInput.Out → Compute.In`
- `Compute.Out → HTTPReply.In`

**Configuración del nodo HTTP Input:**
- Pestaña *Basic* → **URL path suffix:** `/calculadora`
- **Message domain:** `JSON`

**Configuración del nodo Compute:**
- Pestaña *Basic* → **ESQL module:** (se llena automáticamente al crear el archivo ESQL en el siguiente paso)

> ⚠️ **Importante:** El nodo HTTP Input en ACE usa internamente el tipo `ComIbmWSInput.msgnode`. No lo confundas con el nodo `ComIbmHTTPInput`, que ya no existe en v13.

---

## Fase 4 — Lógica de negocio en ESQL

### Paso 8 — Crear el archivo ESQL (Calculadora_Compute.esql)

Clic derecho en `CalculadoraApp` → **New → ESQL File**. Nombre: `Calculadora_Compute`. Haz clic en **Finish**.

Reemplaza el contenido del archivo con el siguiente código:

```esql
CREATE COMPUTE MODULE Calculadora_Compute
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        -- Leer los valores de entrada del JSON recibido
        DECLARE vNum1   DECIMAL InputRoot.JSON.Data.num1;
        DECLARE vNum2   DECIMAL InputRoot.JSON.Data.num2;
        DECLARE vOp     CHARACTER InputRoot.JSON.Data.operador;
        DECLARE vResult DECIMAL 0;
        DECLARE vError  CHARACTER '';

        -- Realizar la operación solicitada
        IF vOp = '+' THEN
            SET vResult = vNum1 + vNum2;
        ELSEIF vOp = '-' THEN
            SET vResult = vNum1 - vNum2;
        ELSEIF vOp = '*' THEN
            SET vResult = vNum1 * vNum2;
        ELSEIF vOp = '/' THEN
            IF vNum2 = 0 THEN
                SET vError = 'División entre cero no permitida';
            ELSE
                SET vResult = vNum1 / vNum2;
            END IF;
        ELSE
            SET vError = 'Operador no válido. Use: +, -, *, /';
        END IF;

        -- Construir la respuesta JSON
        SET OutputRoot.Properties        = InputRoot.Properties;
        CREATE LASTCHILD OF OutputRoot DOMAIN 'JSON';
        CREATE FIELD OutputRoot.JSON.Data;

        IF vError = '' THEN
            SET OutputRoot.JSON.Data.resultado  = vResult;
            SET OutputRoot.JSON.Data.operacion  =
                CAST(vNum1 AS CHARACTER) || ' ' || vOp
                || ' ' || CAST(vNum2 AS CHARACTER);
            SET OutputRoot.JSON.Data.error      = NULL;
        ELSE
            SET OutputRoot.JSON.Data.resultado  = NULL;
            SET OutputRoot.JSON.Data.operacion  = NULL;
            SET OutputRoot.JSON.Data.error      = vError;
        END IF;

        -- Ajustar encabezados HTTP de respuesta
        SET OutputLocalEnvironment.Destination.HTTP.ReplyStatusCode = 200;

        RETURN TRUE;
    END;
END MODULE;
```

El módulo lee los campos `num1`, `num2` y `operador` del JSON entrante, calcula el resultado y lo devuelve como JSON.

> **Nota:** Guarda el archivo con **Ctrl+S**. ACE validará la sintaxis automáticamente.

---

### Paso 9 — Vincular el módulo ESQL al nodo Compute

Abre `CalculadoraFlow.msgflow`. Haz doble clic en el nodo **Compute**. En la pestaña *Basic*:

- **ESQL module:** `Calculadora_Compute`
- El campo *Compute expression* debe quedar como: `esql://routine/#Calculadora_Compute.Main`

> **Nota:** Si creaste el módulo antes que el flujo, el Toolkit puede autorellenar este campo. Verifica que coincida exactamente con el nombre del `MODULE` en el archivo `.esql`.

---

## Fase 5 — Despliegue y prueba

### Paso 10 — Desplegar la aplicación en el Integration Server

Desde el Toolkit, clic derecho en `CalculadoraApp` → **Deploy**. Selecciona tu Integration Server `IS_Calculadora` y haz clic en **Finish**.

Alternativamente desde la línea de comandos:

```bash
# Crear el BAR file
mqsicreatebar -data ~/ace-workspace \
  -b CalculadoraApp.bar \
  -a CalculadoraApp

# Desplegar el BAR al Integration Server
mqsideploy IS_Calculadora \
  -e default \
  -a CalculadoraApp.bar
```

> **Nota:** El Integration Server debe estar corriendo. Verifica su estado con `mqsilist IS_Calculadora`.

---

### Paso 11 — Probar el servicio HTTP (puerto 7800)

Antes de probar HTTPS, verifica que el flujo funcione correctamente sobre HTTP:

```bash
curl -s -X POST http://localhost:7800/calculadora \
  -H "Content-Type: application/json" \
  -d '{"num1": 10, "num2": 3, "operador": "+"}'
```

Respuesta esperada:

```json
{
  "resultado": 13,
  "operacion": "10 + 3",
  "error": null
}
```

Prueba la división entre cero:

```bash
curl -s -X POST http://localhost:7800/calculadora \
  -H "Content-Type: application/json" \
  -d '{"num1": 5, "num2": 0, "operador": "/"}'
```

Respuesta esperada:

```json
{
  "resultado": null,
  "operacion": null,
  "error": "División entre cero no permitida"
}
```

---

### Paso 12 — Probar el servicio HTTPS (puerto 7843)

Ahora prueba el mismo endpoint sobre HTTPS. Usa `-k` (o `--insecure`) porque el certificado es auto-firmado y no está en el almacén de confianza del sistema:

```bash
curl -sk -X POST https://localhost:7843/calculadora \
  -H "Content-Type: application/json" \
  -d '{"num1": 15, "num2": 4, "operador": "*"}'
```

Respuesta esperada:

```json
{
  "resultado": 60,
  "operacion": "15 * 4",
  "error": null
}
```

> **Nota:** Para confiar en el certificado sin `-k`, agrégalo al almacén de confianza del sistema o usa la opción `--cacert ~/ace-certs/server.crt` en curl.

---

## Fase 6 — Referencia rápida

### Paso 13 — Contrato de la API: request y response JSON

**Request** — `POST https://localhost:7843/calculadora`

```json
{
  "num1":     <número decimal>,
  "num2":     <número decimal>,
  "operador": "<+, -, *, />"
}
```

**Response exitosa**

```json
{
  "resultado":  <número decimal>,
  "operacion":  "num1 op num2",
  "error":      null
}
```

**Response con error**

```json
{
  "resultado":  null,
  "operacion":  null,
  "error":      "<descripción del error>"
}
```

**Casos de error manejados:**

| Caso | Mensaje de error |
|---|---|
| División entre cero | `División entre cero no permitida` |
| Operador inválido | `Operador no válido. Use: +, -, *, /` |

---

### Paso 14 — Resumen de archivos creados en el proyecto

Al finalizar la guía, tu workspace de ACE debe contener:

```
CalculadoraApp/
├── .project
├── .settings/
│   └── com.ibm.etools.mft.descriptor.base.prefs
├── application.descriptor
├── CalculadoraFlow.msgflow
└── Calculadora_Compute.esql

~/ace-certs/
├── server.key    ← clave privada RSA
├── server.crt    ← certificado X.509 auto-firmado
└── server.p12    ← almacén PKCS#12 para ACE

~/ace-work/IS_Calculadora/config/
└── server.conf.yaml  ← configuración HTTPS del servidor
```

> **Nota:** El `.project` y `application.descriptor` los genera el Toolkit automáticamente. No los edites a mano a menos que sepas exactamente qué cambiar.

---

*Guía generada con IBM Bob para IBM App Connect Enterprise v13*
