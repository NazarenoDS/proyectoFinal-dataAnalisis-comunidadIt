# Fuentes de datos

Registrar acá la fecha real de descarga y verificar la licencia antes del Checkpoint 1.

| # | Dataset | URL | Período | Cobertura | Licencia | Fecha descarga |
|---|---|---|---|---|---|---|
| 1 (principal) | OEDE — Series de empleo y salarios por departamento y sector (mensual) | https://www.argentina.gob.ar/sites/default/files/departamento_series_empleo_y_salarios_mensual_sector_2.csv (índice: https://www.argentina.gob.ar/trabajo/estadisticas/oede-estadisticas-provinciales) | 2019-01 a 2026-03 | ~280.000 filas; depto × sector × mes | No encontré licencia explícita en la página de OEDE: citar "Fuente: OEDE, Ministerio de Capital Humano" y confirmar con el portal | 2026-12-15 |
| 2 | INDEC — Censo 2022, población por provincia (Cuadro 1, **resultados provisionales**, enero 2023) | https://censo.gob.ar/index.php/datos_definitivos_total_pais/ | 2022 | 24 jurisdicciones | Citar fuente INDEC | 2026-12-15 |
| 3 | INDEC — Censo 2010, población por provincia | https://www.indec.gob.ar | 2010 | 24 jurisdicciones | Citar fuente INDEC | 2026-12-15 |
| 4 (opc.) | RIGI — Proyectos aprobados | https://rigi.ar/backend/v1/export/proyectos-aprobados.csv?lang=es (portal: https://rigi.ar) | 2025–2026 | 31 proyectos | **Verificar** | 2026-12-15 |

## Notas

- **OEDE (1):** separador `;`, codificación `latin-1`. Contiene columnas de empleo y salario; este proyecto usa el empleo (y el rubro). La columna de salario se ignora. Verificar en el diccionario de OEDE la definición exacta de "puesto" y la cobertura.
- **Población (2,3):** la densidad (`puestos cada 1.000 hab.`) usa la población 2022 como denominador. La variación intercensal 2010–2022 se usa como foto de crecimiento poblacional y se compara contra el promedio del país. Las tablas están armadas a mano en `data/processed/` a partir de los cuadros del INDEC; el Censo 2022 es el provisional, falta reemplazarlo o aclararlo con el definitivo.
- **RIGI (4):** inversión *declarada*, no ejecutada. Usar solo como contexto (1 slide), no como empleo creado.
- Los archivos crudos se guardan en `data/raw/` y no se commitean (son pesados). Ver `.gitignore`.

## Cómo descargar (referencia)

```bash
mkdir -p data/raw

# (1) OEDE empleo por depto y sector
curl -L "https://www.argentina.gob.ar/sites/default/files/departamento_series_empleo_y_salarios_mensual_sector_2.csv" -o data/raw/oede_depto_sector.csv

# (2) y (3) Población: descargar manualmente desde el Censo
# https://censo.gob.ar/index.php/datos_definitivos_total_pais/

# (4) RIGI (opcional)
curl -L "https://rigi.ar/backend/v1/export/proyectos-aprobados.csv?lang=es" -o data/raw/rigi_proyectos.csv
```
