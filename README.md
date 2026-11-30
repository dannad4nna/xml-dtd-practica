
# Práctica XML y DTD

## Objetivo

Diseñar, construir y validar documentos XML a partir de información no estructurada, definir DTD internos y externos, aplicar cardinalidades y restricciones de atributos, y gestionar el trabajo de forma incremental con Git (commits, ramas y repositorio remoto en GitHub).

## Ejercicio 1: Pedido

### Modelo propuesto

Archivo: `ejercicio1/pedido.xml`

```text
pedido (id)
├── destinatario
├── articulo (codigo)
│   ├── nombre
│   ├── unidades
│   └── precio (moneda)
├── direccion
│   ├── calle
│   ├── numero
│   ├── piso
│   └── letra
└── fecha_entrega
```

| Información  | Valor identificado | Elemento XML propuesto |
|--------------|--------------------|------------------------|
| Destinatario | Juan Pérez         | `<destinatario>`       |
| Artículo     | Teclado Mecánico   | `<articulo>` con `<nombre>` |
| Dirección    | Av. Principal 123, piso 2, letra B | `<direccion>` con `<calle>`, `<numero>`, `<piso>`, `<letra>` |
| Fecha        | 2026-10-05         | `<fecha_entrega>`      |

### Decisiones de diseño

1. **¿Conviene almacenar la dirección como un único texto?** No. Un texto único obliga a analizarlo manualmente para obtener cada parte.
2. **Ventajas de separar sus componentes:** se puede buscar, ordenar o filtrar por calle, número, piso o letra, y se evitan ambigüedades.
3. **Fecha:** se almacena en formato ISO 8601 (`AAAA-MM-DD`), que se ordena correctamente como texto y es fácil de procesar.
4. **Atributo o elemento:** son atributos los identificadores y metadatos (`id` del pedido, `codigo` del artículo, `moneda` del precio). Son elementos los datos que forman el contenido del documento (destinatario, nombre, dirección, fecha).


## Ejercicio 2: Nota

### DTD externo

Archivos: `ejercicio2/nota.xml` y `ejercicio2/nota.dtd`

```dtd
<!ELEMENT nota (para, de, titulo, contenido)>
<!ELEMENT para (#PCDATA)>
<!ELEMENT de (#PCDATA)>
<!ELEMENT titulo (#PCDATA)>
<!ELEMENT contenido (#PCDATA)>
```

Asociación en el XML: `<!DOCTYPE nota SYSTEM "nota.dtd">`

| Elemento    | Contenido esperado | Declaración DTD |
|-------------|--------------------|-----------------|
| `nota`      | elementos          | `<!ELEMENT nota (para, de, titulo, contenido)>` |
| `para`      | texto              | `<!ELEMENT para (#PCDATA)>` |
| `de`        | texto              | `<!ELEMENT de (#PCDATA)>` |
| `titulo`    | texto              | `<!ELEMENT titulo (#PCDATA)>` |
| `contenido` | texto              | `<!ELEMENT contenido (#PCDATA)>` |

Análisis:

1. Elemento raíz: `nota`.
2. `para` aparece una sola vez.
3. El orden es significativo: el DTD usa una secuencia (`para, de, titulo, contenido`).
4. `nota` contiene otros elementos; los demás contienen solo texto.

### DTD interno

Archivo: `ejercicio2/nota-interno.xml`. El mismo DTD se escribe dentro del documento:

```xml
<!DOCTYPE nota [
  <!ELEMENT nota (para, de, titulo, contenido)>
  <!ELEMENT para (#PCDATA)>
  <!ELEMENT de (#PCDATA)>
  <!ELEMENT titulo (#PCDATA)>
  <!ELEMENT contenido (#PCDATA)>
]>
```

| Característica                      | DTD interno | DTD externo |
|-------------------------------------|-------------|-------------|
| Ubicación                           | Dentro del propio XML, en el `DOCTYPE` | En un archivo `.dtd` aparte |
| Reutilizable entre XML              | No          | Sí |
| Archivo adicional                   | No          | Sí |
| Conveniente para un único documento | Sí          | No |
| Conveniente para muchos documentos  | No          | Sí |

### Pruebas realizadas

| Modificación       | ¿Bien formado? | ¿Válido? | ¿Por qué? |
|--------------------|----------------|----------|-----------|
| Cambiar `para` por `destinatario` | Sí | No | El DTD no declara `destinatario` y falta `para`, que es obligatorio |
| Cambiar orden de `para` y `de`    | Sí | No | El DTD exige la secuencia `para, de, ...` |
| Agregar `telefono`                | Sí | No | `telefono` no está declarado y no forma parte del modelo de `nota` |

En los tres casos el XML sigue bien formado (etiquetas cerradas y bien anidadas), pero deja de ser válido respecto al DTD.

## Ejercicio 3: Matrícula

### Modelo

Archivo: `ejercicio3/matricula.xml`

```text
matricula
├── personal
│   ├── dni
│   ├── nombre
│   ├── titulacion
│   ├── curso_academico
│   └── domicilios
│       └── domicilio+  (atributo tipo)
└── pago
    └── tipo_matricula
```

- **Elementos simples:** `dni`, `nombre`, `titulacion`, `curso_academico`, `domicilio`, `tipo_matricula`.
- **Elementos compuestos:** `matricula`, `personal`, `domicilios`, `pago`.
- **Elemento repetible:** `domicilio`.
- **Atributo:** `tipo` en `domicilio`.

### Cardinalidad

| Símbolo | Significado |
|---------|-------------|
| `?`     | cero o uno  |
| `*`     | cero o más  |
| `+`     | uno o más   |

El requisito "al menos un domicilio" corresponde a `+`:

```dtd
<!ELEMENT domicilios (domicilio+)>
```

Al eliminar todos los domicilios: el XML sigue **bien formado**, pero **no es válido**, porque el operador `+` exige al menos una aparición de `domicilio`.

### Restricción del atributo tipo

El atributo `tipo` es obligatorio y solo admite `familiar` o `habitual`, expresado como enumeración:

```dtd
<!ATTLIST domicilio tipo (familiar|habitual) #REQUIRED>
```

### DTD externo

Archivo: `ejercicio3/matricula.dtd`

```dtd
<!ELEMENT matricula (personal, pago)>
<!ELEMENT personal (dni, nombre, titulacion, curso_academico, domicilios)>
<!ELEMENT dni (#PCDATA)>
<!ELEMENT nombre (#PCDATA)>
<!ELEMENT titulacion (#PCDATA)>
<!ELEMENT curso_academico (#PCDATA)>
<!ELEMENT domicilios (domicilio+)>
<!ELEMENT domicilio (#PCDATA)>
<!ATTLIST domicilio tipo (familiar|habitual) #REQUIRED>
<!ELEMENT pago (tipo_matricula)>
<!ELEMENT tipo_matricula (#PCDATA)>
```

### DTD interno

Archivo: `ejercicio3/matricula-interno.xml`, desarrollado en la rama `dtd-interno-matricula` y fusionado en `main`. Contiene las mismas declaraciones dentro de `<!DOCTYPE matricula [ ... ]>`.

### Pruebas realizadas

| Caso              | Predicción | Resultado | Explicación |
|-------------------|------------|-----------|-------------|
| `tipo="familiar"` | Válido     | Válido    | Valor permitido por la enumeración |
| `tipo="habitual"` | Válido     | Válido    | Valor permitido por la enumeración |
| `tipo="temporal"` | No válido  | No válido | El valor no pertenece a la enumeración |
| sin `tipo`        | No válido  | No válido | El atributo es `#REQUIRED` |
| sin ningún `domicilio` | No válido | No válido | `domicilio+` exige al menos uno |


## Conclusiones

1. **¿Diferencia entre XML bien formado y válido?** Un XML bien formado cumple las reglas sintácticas (una raíz, etiquetas cerradas, anidamiento correcto). Un XML válido, además de estar bien formado, cumple las reglas de un DTD.
2. **¿Qué función cumple un DTD?** Define la estructura permitida de un documento: qué elementos existen, en qué orden, cuántas veces y qué atributos tienen.
3. **¿Diferencia entre DTD interno y externo?** El interno se escribe dentro del XML y sirve para un solo documento. El externo está en un archivo `.dtd` y puede reutilizarse en muchos documentos.
4. **¿Cómo se expresa cardinalidad en DTD?** Con los operadores `?` (cero o uno), `*` (cero o más) y `+` (uno o más). Sin operador, el elemento aparece exactamente una vez.
5. **¿Cómo restringir un atributo a determinados valores?** Con una enumeración en `ATTLIST`, por ejemplo `tipo (familiar|habitual) #REQUIRED`.
6. **¿Qué ventaja proporcionó Git durante las pruebas?** Permitió modificar los documentos para probar errores con la seguridad de poder volver al estado válido en cualquier momento, y dejó registrado el proceso paso a paso.
7. **¿Qué utilidad tuvieron `git diff` y `git restore`?** `git diff` mostró exactamente qué se había cambiado en cada prueba, y `git restore` devolvió el archivo al último estado válido sin rehacerlo a mano.
8. **¿Qué ventaja proporcionó una rama?** Permitió desarrollar la variante con DTD interno de forma aislada, sin afectar la rama principal, e integrarla con `git merge` cuando estuvo lista.
