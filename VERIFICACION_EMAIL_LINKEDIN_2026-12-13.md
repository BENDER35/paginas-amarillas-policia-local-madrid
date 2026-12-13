# Verificación email + LinkedIn — paginas_amarillas_pollocmad (v1.1.0, 2026-12-13)

Actualización masiva de la serie `paginas_amarillas_*`: búsqueda por correo y LinkedIn, verificación de correos e importación desde `sc_env_can (open)/enviados.json`.

- LinkedIn corporativo asignado: `(ninguno verificado)`
- Filas con LinkedIn tras la actualización: 0
- Correos con MX correcto en esta pasada: 0
- Correos importados desde enviados.json: 0

## Ficheros de datos

- Base mínima verificada creada: `datos/contactos.csv`

## Avisos

- Proyecto anidado policia-madrid-search sin correos en codigo; base minima sin correo publicado verificado.
- Carpeta sin base de datos previa: creada base minima verificada.

## Idiomas de documentación

- es: `policia-madrid-search/README.es.md`
- en: `policia-madrid-search/README.en.md`
- eu: `policia-madrid-search/README.eu.md`
- ast: `policia-madrid-search/README.ast.md`

## Búsqueda por correo / LinkedIn

```bash
python3 buscar_contactos.py --email texto
python3 buscar_contactos.py --linkedin empresa
python3 buscar_contactos.py --con-email
python3 buscar_contactos.py --con-linkedin
```


Nota: `email_verificacion` = `ok_mx` (sintaxis + MX), `sintaxis_ok_sin_mx`, `sintaxis_invalida` o `sin_correo_publicado`. La titularidad de los correos importados desde enviados.json se infiere del localpart/dominio y debe confirmarse en la fuente oficial. No se han añadido perfiles personales de LinkedIn sin verificación concluyente.
