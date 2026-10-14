# **1. REQUISITOS DE NEGOCIO ¿Por qué?.**

* **Metas:** Ayudar a la gente a aprovechar la ropa que ya tiene, ahorrar tiempo al vestirse y comprar de forma más consciente.
* **ROI:** El usuario ahorra dinero al no comprar prendas que no combinan; la app podría monetizarse con versión premium o alianzas con tiendas.
* **Impacto:** Menos compras impulsivas, menos desperdicio textil (consumo responsable) y mejor uso del closet.

# **2. REQUISITOS DE LOS INTERESADOS ¿Qué necesita cada tipo de usuario?.**

* **Usuario final:** Subir prendas rápido, ver su closet, recibir outfits según clima y ocasión, saber si una compra vale la pena y poder borrar sus fotos.
* **Administrador:** Gestionar categorías y reglas de combinación, revisar errores y monitorear el uso del sistema.
* **Jurado/escuela (si es proyecto):** Que la lógica de combinación sea explicable y el proyecto sea viable.

# **3. REQUISITOS DEL SISTEMA .solución integral.**

* **HW:** Servidor o hosting para la app web, almacenamiento para imágenes; el usuario usa celular o PC con cámara.
* **Red:** Conexión a internet para consultar la API de clima y acceder a la app; comunicación segura con HTTPS.
* **SW:** Flask (backend), SQLite o PostgreSQL (base de datos), rembg (quitar fondo), k-means (color dominante) y una API gratuita de clima.

# **4. REQUISITOS DE SOFTWARE FUNCIONES, ENTRADAS, SALIDAS Y REGLAS.**

* **Funciones:** Registrar prendas, generar conjuntos, filtrar por ocasión y clima, guardar historial de uso, analizar huecos y simular “¿Debo comprarlo?”.**
* **Entradas:** Foto de la prenda, categoría, ocasión (“entrevista”, “clase”, “salida”), ubicación para el clima y prenda que se quiere comprar.**
* **Salidas:** Closet organizado, outfits sugeridos, prendas olvidadas, número de conjuntos nuevos que daría una prenda y usos necesarios para que valga la pena.**
* **Reglas:**
* >  Un conjunto no puede tener dos prendas del mismo tipo (no dos pantalones).
* >  Los colores se combinan con teoría del color (neutros, análogos, complementarios).
* >  Las prendas deben corresponder al clima y a la ocasión.
* >  No se debe repetir el mismo outfit muy seguido.
* >  El usuario puede borrar todas sus fotos y datos.

# **REQUISITOS FUNCIONALES**

* > RF-01 El sistema debe permitir registrarse e iniciar sesión.
* > RF-02 El sistema debe permitir subir la foto de una prenda y asignarle una categoría.
* > RF-03 El sistema debe quitar el fondo de la foto automáticamente.
* > RF-04 El sistema debe detectar el color dominante de la prenda.
* > RF-05 El sistema debe mostrar el closet filtrado por categoría o color.
* > RF-06 El sistema debe generar conjuntos con reglas de color y tipo de prenda.
* > RF-07 El sistema debe sugerir el outfit del día según el clima y la ocasión.
* > RF-08 El sistema debe registrar qué prendas usó el usuario y cuándo.
* > RF-09 El sistema debe mostrar las prendas olvidadas o poco usadas.
* > RF-10 El sistema debe calcular cuántos conjuntos nuevos daría una prenda (“¿Debo comprarlo?”).
* > RF-11 El sistema debe permitir editar y eliminar prendas.
* > RF-12: El sistema debe permitir borrar la cuenta y todos los datos.

# **REQUISITOS NO FUNCIONALES**

* >  RNF-01 Rendimiento: generar conjuntos en menos de 3 segundos.
* >  RNF-02 Seguridad: contraseñas cifradas y conexión por HTTPS.
* >  RNF-03 Privacidad: cada usuario solo ve sus propias fotos.
* >  RNF-04 Usabilidad: registrar una prenda en máximo 3 pasos.
* >  RNF-05 Compatibilidad: funcionar en navegador de celular y PC.
* >  RNF-06 Disponibilidad: si falla la API de clima, la app sigue funcionando sin esa sugerencia.
* >  RNF-07 Almacenamiento: comprimir imágenes y limitar su tamaño (por ejemplo, 5 MB).
* >  RNF-08 Mantenibilidad: código organizado (Flask por módulos) y reglas de combinación fáciles de modificar.