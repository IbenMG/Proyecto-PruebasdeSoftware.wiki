***

# Entrega 3: Pruebas E2E con Selenium y automatización en CI/CD

## 1. Objetivo y alcance

Esta entrega incorpora pruebas automatizadas de interfaz sobre **CrowdStarter**, una aplicación con backend **Django** y frontend **React/Vite**.

Las pruebas utilizan **Selenium WebDriver y pytest** para reproducir interacciones del usuario, comprobar validaciones y verificar flujos de autenticación y gestión de campañas.

La integración con **Jenkins** permite ejecutar la suite dentro del pipeline, publicar resultados **JUnit**, conservar evidencia de fallos y notificar el resultado a **Slack**. Su implementación final debe comprobarse mediante un build que ejecute Selenium, no solamente la etapa anterior de Playwright.

Se conserva la suite anterior de Playwright como antecedente. La suite documentada aquí corresponde a los archivos de **Selenium**, ubicados en `selenium_tests/`.

## 2. Herramientas y estrategia de pruebas

| Herramienta | Función |
|---|---|
| Selenium WebDriver | Controlar el navegador e interactuar con la aplicación |
| pytest | Descubrir, organizar y ejecutar los casos |
| Microsoft Edge | Navegador utilizado en las ejecuciones locales |
| requests | Preparar usuarios y campañas mediante la API y comprobar persistencia |
| Jenkins | Ejecutar el pipeline y publicar resultados |
| Slack Notification | Enviar notificaciones del resultado del build |

### Configuración

La configuración compartida está en `selenium_tests/conftest.py` e incluye:

- Un navegador nuevo por prueba.
- Ejecución **headless** configurable mediante `HEADLESS`.
- Selección de navegador mediante `SELENIUM_BROWSER`.
- Dirección del frontend mediante `BASE_URL`.
- Dirección de la API mediante `TEST_API_URL`.
- Esperas explícitas para interactuar con elementos disponibles.
- Capturas PNG y HTML de la página cuando falla una prueba.
- Cierre del navegador al terminar.

### Preparación y aislamiento de datos

Los casos crean usuarios con identificadores únicos para reducir interferencias entre ejecuciones. Algunas pruebas preparan usuarios y campañas mediante la API para concentrar la interacción del navegador en el flujo bajo prueba. Otras, como registro e inicio de sesión, realizan el proceso desde la interfaz.

El pipeline de Jenkins utiliza una base SQLite independiente, `jenkins.sqlite3`, que se elimina y migra al comenzar cada ejecución. Esto proporciona aislamiento **entre builds**, no reinicio entre cada caso.

Las pruebas deben ejecutarse sobre un entorno de pruebas, ya que crean y modifican datos.

## 3. Organización de los archivos

```text
selenium_tests/
├── conftest.py
├── test_auth.py
├── test_campanias.py
├── test_eliminar.py
├── test_entrega2.py
└── test_login.py
```

`conftest.py` proporciona fixtures y funciones compartidas para navegador, cuentas, campañas, llamadas a la API y evidencia.

Por compatibilidad con la primera versión, `test_login.py` contiene también pruebas de registro, navegación, búsqueda y CRUD; no se limita al login.

## 4. Catálogo de pruebas: 26 casos recopilados

| ID | Archivo | Caso | Resultado esperado |
|---|---|---|---|
| SEL-01 | `test_auth.py` | Correo inválido y contraseña vacía | Rechaza el correo y muestra la validación de contraseña |
| SEL-02 | `test_auth.py` | Credenciales incorrectas | Muestra el error genérico de autenticación |
| SEL-03 | `test_auth.py` | Registro de menor de edad | Impide el registro y muestra la alerta |
| SEL-04 | `test_auth.py` | Registro e inicio de sesión | Crea una cuenta, permite ingresar y cerrar sesión |
| SEL-05 | `test_campanias.py` | Crear, editar y listar campaña propia | Persiste la campaña y muestra la edición en el listado |
| SEL-06 | `test_campanias.py` | Validaciones de campaña | Rechaza campos vacíos, meta cero y fecha pasada |
| SEL-07 | `test_campanias.py` | Donación simulada | Un tercero dona y se actualiza el progreso |
| SEL-08 | `test_eliminar.py` | Cancelar y confirmar eliminación | Cancelar conserva la campaña; confirmar la elimina |
| SEL-09 | `test_entrega2.py` | Búsqueda normalizada y sin resultados | Ignora tildes/mayúsculas, ordena coincidencias y muestra ausencia de resultados |
| SEL-10 | `test_entrega2.py` | HU06 y HU07 | Ordena checkpoints y permite publicar una actualización |
| SEL-11 | `test_login.py` | Correo inválido | Bloquea el envío y conserva la vista de login |
| SEL-12 | `test_login.py` | Contraseña en blanco | Muestra “Contraseña requerida” |
| SEL-13 | `test_login.py` | Cuenta inexistente | Muestra “Correo o contraseña incorrectos” |
| SEL-14 | `test_login.py` | Registro sin nombre de usuario | El campo obligatorio bloquea el envío |
| SEL-15 | `test_login.py` | Registro sin correo | El campo obligatorio bloquea el envío |
| SEL-16 | `test_login.py` | Registro sin contraseña | El campo obligatorio bloquea el envío |
| SEL-17 | `test_login.py` | Registro sin fecha de nacimiento | El campo obligatorio bloquea el envío |
| SEL-18 | `test_login.py` | Correo de registro inválido | Rechaza el formato |
| SEL-19 | `test_login.py` | Registro de menor | Mantiene la vista de registro y muestra la alerta |
| SEL-20 | `test_login.py` | Registro, duplicados, login y logout | Crea cuenta, rechaza duplicados, inicia sesión y elimina el token al salir |
| SEL-21 | `test_login.py` | Acceso sin sesión a `/main` | Redirige al login |
| SEL-22 | `test_login.py` | Acceso sin sesión a `/campaigns/create` | Redirige al login |
| SEL-23 | `test_login.py` | Acceso sin sesión a `/campaigns/my` | Redirige al login |
| SEL-24 | `test_login.py` | CRUD de campaña | Crea, consulta, edita, lista y elimina una campaña |
| SEL-25 | `test_login.py` | Búsqueda y detalle | Encuentra una campaña y abre el detalle correspondiente |
| SEL-26 | `test_login.py` | Eliminación por otro usuario | Oculta controles, rechaza el DELETE con 403 y conserva la campaña |

Los casos SEL-14 a SEL-17 y SEL-21 a SEL-23 se generan mediante parametrización de pytest. Existen escenarios repetidos entre archivos: **26 casos ejecutables no equivalen a 26 funcionalidades distintas**.

Las donaciones son simuladas; las pruebas no realizan pagos reales.

## 5. Ejecución local

### Requisitos

- Python y entorno virtual del proyecto.
- Node.js y dependencias del frontend.
- Microsoft Edge instalado.
- Dependencias Python del proyecto, Selenium y requests.
- `DJANGO_SECRET_KEY` configurada mediante variable de entorno.

Los siguientes comandos corresponden a **PowerShell**.

### Terminal 1: backend

Desde la raíz del repositorio, con el entorno virtual activado:

```powershell
python -m pip install -r requirements.txt
python -m pip install selenium requests tzdata

$env:DJANGO_SECRET_KEY = python -c "import secrets; print(secrets.token_urlsafe(64))"
$env:DB_ENGINE = "django.db.backends.sqlite3"
$env:DB_NAME = "e2e-local.sqlite3"

python manage.py migrate --noinput
python manage.py runserver 127.0.0.1:8001 --noreload
```

La base `e2e-local.sqlite3` debe permanecer fuera del seguimiento de Git.

### Terminal 2: frontend

```powershell
cd frontend
npm ci

$env:VITE_API_URL = "http://127.0.0.1:8001/api"
npm run dev -- --host 127.0.0.1 --port 5174
```

### Terminal 3: Selenium

Desde la raíz del repositorio, con el entorno virtual activado:

```powershell
$env:SELENIUM_BROWSER = "edge"
$env:HEADLESS = "1"
$env:BASE_URL = "http://127.0.0.1:5174"
$env:TEST_API_URL = "http://127.0.0.1:8001/api"

python -m pytest selenium_tests -v --tb=short --junitxml=reports/selenium/results.xml
```

Para mostrar el navegador:

```powershell
$env:HEADLESS = "0"
```

Para comprobar el descubrimiento de casos sin ejecutarlos:

```powershell
python -m pytest selenium_tests --collect-only -q
```

## 6. Integración con Jenkins

> **Estado por confirmar:** la última ejecución de Jenkins aportada todavía usaba la etapa Playwright. Esta sección describe la configuración necesaria para integrar Selenium. Completar y verificar antes de presentar la automatización como terminada.

La etapa Selenium debe ejecutarse después de preparar el backend y el frontend.

El agente necesita Python, Node.js, las dependencias del proyecto, Selenium, requests, el navegador seleccionado y su controlador compatible. Django y Vite deben permanecer disponibles durante las pruebas.

La instalación del Chromium de Playwright **no sustituye automáticamente** la preparación del navegador y controlador de Selenium.

Variables para CI:

```text
CI=true
HEADLESS=1
BASE_URL=http://127.0.0.1:5173
TEST_API_URL=http://127.0.0.1:8000/api
```

Configurar `SELENIUM_BROWSER` como `edge` o `chrome` según el navegador disponible en el agente.

Comando de ejecución:

```bash
python -m pytest selenium_tests -v --tb=short \
  --junitxml=reports/selenium/results.xml
```

Si una prueba falla, pytest devuelve un código distinto de cero. Jenkins debe conservar esa salida como fallo del build, sin ocultarla mediante `|| true`.

### Publicación de resultados

El bloque `post { always { ... } }` debe incluir el XML de Selenium y sus evidencias:

```groovy
junit(
    testResults: 'reports/selenium/results.xml',
    allowEmptyResults: false
)

archiveArtifacts(
    artifacts: 'reports/selenium/**/*',
    allowEmptyArchive: true
)
```

Este fragmento se integra con la publicación existente de reportes backend; no la reemplaza.

**Importante:** el patrón anterior `reports/*.xml` no incluye `reports/selenium/results.xml`. Debe incorporarse explícitamente o utilizar un patrón recursivo.

## 7. Ejecución automática y Slack

La conexión prevista es:

```text
Push a la rama configurada
    → GitHub Webhook
    → ngrok
    → Jenkins
    → Pruebas Selenium
    → JUnit y artefactos
    → Slack
```

El job debe tener habilitado **GitHub hook trigger for GITScm polling** y apuntar a la rama que contiene los tests y el `Jenkinsfile` actualizado.

ngrok permite que GitHub alcance Jenkins local mediante una URL pública terminada en `/github-webhook/`. El túnel y Jenkins deben permanecer encendidos. Una ejecución manual no demuestra que el webhook esté funcionando.

Slack se conecta directamente desde Jenkins mediante **Slack Notification**, una credencial **Secret text** y el bot agregado a `#crowdstarter-ci`.

Comprobar mensajes reales de éxito y fallo. Un build verde, por sí solo, no demuestra que la notificación haya llegado. No incluir tokens, contraseñas ni credenciales en el repositorio o las capturas.

## 8. Evidencias y estado de validación

La suite genera:

- Resultado de cada caso en consola.
- JUnit en `reports/selenium/results.xml`.
- Captura PNG cuando falla una prueba.
- HTML de la página en el momento del fallo.
- Artefactos publicados por Jenkins cuando la etapa esté integrada.

La última ejecución completa verificada durante la preparación obtuvo **25 casos aprobados y un fallo en HU06**. Se corrigió la espera de los checkpoints, pero corresponde ejecutar nuevamente la suite antes de registrar el resultado final.

Completar con evidencia real:

| Evidencia | Referencia |
|---|---|
| Commit final probado | [COMPLETAR] |
| Resultado final de los 26 casos | [Captura de ejecución local: 26 aprobados](https://github.com/IbenMG/Proyecto-PruebasdeSoftware/blob/main/capturas/tests_selenium.png) |
| Build Jenkins con etapa Selenium | [Captura de Jenkins](https://github.com/IbenMG/Proyecto-PruebasdeSoftware/blob/main/capturas/jenkins.png). Pendiente evidencia de Selenium en Jenkins. |
| Ejecución automática por webhook | [Captura de configuración del webhook](https://github.com/IbenMG/Proyecto-PruebasdeSoftware/blob/main/capturas/webhook.png). |
| Notificación Slack SUCCESS/FAILURE | [Captura de notificaciones de éxito y fallo](https://github.com/IbenMG/Proyecto-PruebasdeSoftware/blob/main/capturas/slack.png) |
| Video autoexplicativo | [COMPLETAR](https://usmcl-my.sharepoint.com/personal/iben_munoz_usm_cl/_layouts/15/stream.aspx?id=%2Fpersonal%2Fiben%5Fmunoz%5Fusm%5Fcl%2FDocuments%2FGrabaciones%2Fvideoentrega3%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Eac64e25a%2D08d1%2D436a%2Db2fa%2D2851ff214def) |

## 9. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| pytest no encontraba todos los archivos | Nombres sin `.py` o sin prefijo `test_` | Normalizar nombres y comprobar con `--collect-only` |
| `requests is not defined` | Faltaba el import en `conftest.py` | Importar requests y asegurar su instalación |
| Fixtures inexistentes | Se mezclaron versiones diferentes de la suite | Unificar `driver`, `base_url`, `account`, `api` y `campaign` |
| Timeouts al registrar | El ingreso de fechas dependía del formato regional | Asignar fecha ISO y emitir eventos compatibles con React |
| Título duplicado al editar | `clear()` no actualizaba correctamente el campo controlado | Seleccionar y borrar mediante teclado antes de escribir |
| Búsqueda no encontraba elementos | Selectores no coincidentes con el HTML real | Corregir selectores del campo y la lista |
| HU06 comprobaba una lista vacía | El encabezado también existía en el formulario anterior | Esperar explícitamente los dos checkpoints; pendiente de revalidación |
| Jenkins no encontraba Python | Se inició el contenedor antiguo | Arrancar la imagen preparada `crowdstarter-jenkins:e2` |
