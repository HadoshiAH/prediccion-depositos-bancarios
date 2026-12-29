# ¿A quién llamar primero? Regresión logística para campañas bancarias

## 1. Planteamiento del problema

### Contexto

Un banco ofrece depósitos a plazo por teléfono. Cada llamada cuesta tiempo del call center y la mayoría de los clientes no acepta, así que llamar a toda la base, o llamar al azar, gasta recursos en personas con poca intención de contratar.

### Problema

El banco necesita decidir a quién contactar primero **antes de hacer la llamada**, usando solo lo que ya sabe del cliente y de campañas anteriores.

### Pregunta de negocio

> Si el call center solo puede llamar al 20 % de la base, ¿a qué clientes debería contactar para colocar más depósitos a plazo?

### Objetivo general

Construir un modelo de regresión logística que estime la probabilidad de que un cliente contrate un depósito a plazo y usar esa probabilidad para priorizar las llamadas.

### Objetivos específicos

1. Conocer el perfil de los clientes que aceptan y de los que rechazan la oferta.
2. Preparar los datos sin usar información que no existiría al momento de decidir la llamada.
3. Entrenar el modelo e interpretar qué variables suben o bajan la probabilidad de contratación (odds ratios).
4. Medir qué tan bien ordena a los clientes, con AUC, KS y lift, y si sus probabilidades son confiables (calibración).
5. Traducir el resultado a una regla de contacto y compararla con llamar al azar.

### Tipo de problema

Clasificación binaria supervisada. La variable objetivo es `y`: `yes` si el cliente contrató el depósito y `no` si no lo hizo.

### Alcance y limitaciones

- Los datos son de un banco portugués, no peruano. El método se puede replicar; los coeficientes no se trasladan directamente al mercado local.
- El modelo muestra asociaciones, no causas.
- Los costos y ganancias en soles que use en la evaluación serán supuestos míos, no cifras del banco.

## 2. Datos

| Característica | Detalle |
|---|---|
| Fuente | Bank Marketing, UCI Machine Learning Repository |
| Archivo | `bank-additional-full.csv` (separador `;`) |
| Tamaño | 41 188 registros y 21 columnas (20 variables de entrada y 1 objetivo) |
| Periodo | Mayo de 2008 a noviembre de 2010, ordenado por fecha |
| Licencia | CC BY 4.0 |

## 3. Glosario de variables

### Datos del cliente

| Variable | Tipo | Descripción | Valores o unidad | ¿Faltantes? |
|---|---|---|---|---|
| `age` | Entera | Edad del cliente | Años | No |
| `job` | Categórica | Tipo de trabajo | `admin.`, `blue-collar`, `entrepreneur`, `housemaid`, `management`, `retired`, `self-employed`, `services`, `student`, `technician`, `unemployed`, `unknown` | Sí, como `unknown` |
| `marital` | Categórica | Estado civil; `divorced` incluye a personas viudas | `divorced`, `married`, `single`, `unknown` | Sí, como `unknown` |
| `education` | Categórica | Nivel educativo | `basic.4y`, `basic.6y`, `basic.9y`, `high.school`, `illiterate`, `professional.course`, `university.degree`, `unknown` | Sí, como `unknown` |
| `default` | Categórica | ¿Tiene un crédito en mora? | `yes`, `no`, `unknown` | Sí, como `unknown` |
| `housing` | Categórica | ¿Tiene préstamo hipotecario? | `yes`, `no`, `unknown` | Sí, como `unknown` |
| `loan` | Categórica | ¿Tiene préstamo personal? | `yes`, `no`, `unknown` | Sí, como `unknown` |

### Último contacto de la campaña actual

| Variable | Tipo | Descripción | Valores o unidad | ¿Faltantes? |
|---|---|---|---|---|
| `contact` | Categórica | Medio de contacto | `cellular`, `telephone` | No |
| `month` | Categórica | Mes del último contacto | `jan` a `dec` | No |
| `day_of_week` | Categórica | Día de la semana del último contacto | `mon`, `tue`, `wed`, `thu`, `fri` | No |
| `duration` | Entera | Duración de la última llamada. **Se excluye del modelo** | Segundos | No |

### Historial de campañas

| Variable | Tipo | Descripción | Valores o unidad | ¿Faltantes? |
|---|---|---|---|---|
| `campaign` | Entera | Contactos hechos al cliente en esta campaña, incluido el último | Cantidad | No |
| `pdays` | Entera | Días desde el último contacto de una campaña anterior | Días; `999` si nunca fue contactado | Sí, como `999` |
| `previous` | Entera | Contactos hechos al cliente antes de esta campaña | Cantidad | No |
| `poutcome` | Categórica | Resultado de la campaña anterior | `success`, `failure`, `nonexistent` | No; `nonexistent` indica que no hubo campaña previa |

### Contexto económico

| Variable | Tipo | Descripción | Frecuencia | ¿Faltantes? |
|---|---|---|---|---|
| `emp.var.rate` | Decimal | Tasa de variación del empleo | Trimestral | No |
| `cons.price.idx` | Decimal | Índice de precios al consumidor | Mensual | No |
| `cons.conf.idx` | Decimal | Índice de confianza del consumidor | Mensual | No |
| `euribor3m` | Decimal | Tasa Euribor a 3 meses | Diaria | No |
| `nr.employed` | Decimal | Número de empleados | Trimestral | No |

### Variable objetivo

| Variable | Tipo | Descripción | Valores |
|---|---|---|---|
| `y` | Binaria | ¿El cliente contrató el depósito a plazo? | `yes`, `no` |

## 4. Notas sobre los datos

- **`duration` queda fuera del modelo.** La duración solo se conoce cuando la llamada termina, y en ese momento también se conoce la respuesta. Usarla sería fuga de información.
- **Los faltantes no aparecen como nulos.** Están escritos como `unknown`, así que `isna()` no los detecta.
- **`pdays = 999` no es una cantidad de días.** El glosario oficial lo define como "nunca contactado", pero 4110 clientes con ese valor sí tuvieron contactos previos (`previous` mayor que 0), todos con una campaña anterior fallida. Se interpreta como "sin días registrados" y necesita un tratamiento propio.
- **Las variables económicas describen el momento, no al cliente.** Todos los clientes llamados en la misma fecha comparten los mismos valores. Además, pueden estar muy correlacionadas entre sí, algo que debo revisar antes de interpretar los coeficientes.
- **La tabla de variables de UCI mezcla dos versiones del dataset.** Por ejemplo, `balance` y `pdays = -1` pertenecen a `bank-full.csv`, no a este archivo.

## 5. Referencia

Moro, S., Rita, P. y Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
