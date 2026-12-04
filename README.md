# Pausas Activas SST — Demostración

Demo pública y navegable del programa de pausas activas para personal de pie y esfuerzo físico, construido sobre el SG-SST colombiano (Decreto 1072, Resolución 0312, ISO 45001).

**Todo lo que se ve aquí es ficticio:** la empresa, las personas, las cédulas y las firmas. No hay datos reales de ningún trabajador.

> **Clave de administrador y de líder: `admin123`**
> El botón **Reiniciar demo** de la barra naranja restaura los datos de ejemplo cuando quieras.

---

## Qué se puede probar

### Como colaborador
- Escribe una cédula de ejemplo (`10000001` a `10000018`) y haz una pausa guiada de 5 minutos: fotos reales del ejercicio, guía por voz en español, cronómetro y conteo regresivo.
- **Ver mi historial:** pausas del día contra la meta, total del mes, días con meta cumplida, racha y gráfico de los últimos 7 días, con constancia imprimible.
- Prueba `10000006` o `10000015`: tienen recomendación médica registrada y la app lo advierte antes de empezar.

### Como líder (modo grupal)
- **Modo grupal · dirigido por un líder:** la rutina corre en pantalla para todo el equipo y al terminar aparece la lista de asistencia.
- Cada persona **firma con el dedo** en la pantalla. Solo queda marcada después de firmar.
- No hay forma de marcar asistencia sin hacer la pausa: la lista aparece únicamente al terminar la rutina completa.

### Como responsable SST (clave `admin123`)
- **Cumplimiento** del día por colaborador, por área y por turno.
- **Morbilidad sentida** por segmento corporal, con alerta de quienes reportan 3 o más molestias.
- **Actas de asistencia firmadas** de cada pausa grupal, imprimibles.
- **Planilla mensual firmada:** una fila por colaborador y una columna por día del mes, con su firma.
- **Informe mensual de indicadores** para gerencia.
- Carga de personal por Excel, gestión de turnos, QR imprimible para planta.

---

## Qué resuelve

| Problema | Cómo lo aborda |
|---|---|
| La rutina debe variar según la hora | 4 bloques que rotan por franja horaria, configurables |
| Dos turnos de 12 horas que rotan | El turno se deduce de la hora en que se inicia la pausa |
| Inflar el cumplimiento con pausas seguidas | Intervalo mínimo configurable entre pausas |
| Relojes de celular mal configurados | El servidor reconstruye el momento real del registro |
| Evidencia para auditoría | Firma digitalizada por asistente, actas y planilla mensual |
| Detectar lesiones antes de que ocurran | Molestia por segmento corporal, insumo del SVE de DME |
| Planta sin señal | Funciona sin internet; los registros se envían al reconectar |

---

## Diferencias con la versión de producción

Esta demo es **autónoma**: no se conecta a ningún servidor.

| | Producción | Demo |
|---|---|---|
| Base de datos | Google Sheets compartida entre todos los dispositivos | Solo el navegador de quien la visita |
| Datos | Personal real de la empresa | 18 personas ficticias, 21 días de historial |
| Credenciales | URL de Apps Script y clave propias | Sin URL ni clave |

El historial se genera **relativo a la fecha de hoy**, así que la demostración nunca se ve vacía ni desactualizada.

En `apps-script.gs` queda el backend de Google Apps Script que usa la versión real, para consulta.

---

## Publicarla

1. Crea un repositorio y sube todos los archivos manteniendo la carpeta `img/`.
2. **Settings → Pages → Deploy from a branch → `main` / `root`.**
3. En uno o dos minutos queda en `https://tu-usuario.github.io/<repositorio>/`.

Es una PWA: desde el celular se puede instalar con **"Agregar a pantalla de inicio"**.

---

## Tecnología

HTML, CSS y JavaScript sin dependencias ni compilación. Google Apps Script como backend en la versión real. Service worker para funcionamiento sin conexión.
