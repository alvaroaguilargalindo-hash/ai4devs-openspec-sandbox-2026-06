
## Tarea 1
*Micro-tarea:* Parser sencillo de CSV

*Pilar 1 — Herramienta:* Cursor
Flexibilidad de modelos, buena integración y cercanía.

*Pilar 2 — Contexto:* ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…)
Son una serie de datos para el entrenamiento de un modelo de visión artificial.
He omitido la empresa para la que es el proyecto, la fecha en la que se tomaron los datos y el formato del modelo. Ya que tengo claro que necesito una estructura csv concreta.

*Pilar 3 — Prompt:* ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…)

Estás trabajando en el parseo de un archivo CSV.

Transforma el archivo data.csv a un archivo de un formato específico.

Debes de cumplir:
 
 - Las fechas tienen que transformarse de DD/MM/AAAA a MM/DD/AAAA.
 - Los nombres de los archivos deben de contener siempre el prefijo "files/".
 - Debes de copiar los resultados en una rchivo nuevo llamado "processed.csv"

No modifiques el archivo original.
No modifiques ninguno de los datos.

Lee pacientemente el archivo antes de hacer modificaciones.

Genera un nuevo archivo llamado processed.csv con los datos modificados.

*Resultado:* ¿Funcionó a la primera o tuviste que iterar?
 
 Una mejora sería crear un archivo copia del original, le diría que comprobara que no se ha modificado el original y que los datos del procesado están correctos. Por seguridad





## OBSERVACIONES
- Los nombres de las carpetas en cursor y claude no parecen las mismas.
- Tampoco parecen los mismos formatos.
- Es posible tener más de un tipo de herramienta en activo.