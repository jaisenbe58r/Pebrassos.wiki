Vamos a seguir los pasos para crear las tablas de la base de datos como si partiéramos de cero.

Lo primero que necesitamos son unos modelos iniciales. Ya los tenemos: Post y User.

Lo segundo que debemos hacer es invocar al comando init. Desde un terminal ejecuta lo siguiente:

```flask db init```

Después de ejecutarlo verás que se ha creado dentro de la carpeta del proyecto un directorio llamado migrations. Este directorio debes añadirlo al sistema de control de versiones.

A continuación ejecuta el siguiente comando:

```flask db migrate -m "Initial database"```

Lo que hace este comando es generar un nuevo fichero con código python que incluye todos los cambios que hay seguir para actualizar la base de datos. Es un fichero de migración y se guarda en el directorio migrations/versions. Este directorio contiene todos los ficheros de migración de base de datos que se generan con Flask-Migrate. Dentro de él verás que tienes un fichero que se llama algo así como cb86527f8105_initial_database.py

Ábrelo y échale un vistazo. Probablemente no entiendas nada de primeras, pero te puedes hacer una idea de qué está haciendo. Es una buena práctica revisar los ficheros nuevos que se vayan generando y comprobar que todo es correcto. En este caso, podemos apreciar que hay operaciones para crear las tablas blog_user y post, correspondientes a nuestros modelos.

El último paso es llevar a cabo la migración para que se creen estas tablas. Para ello, ejecuta el tercer comando que te adelanté previamente:

```flask db upgrade```

Y… ¡MAGIA! Si lo has hecho todo correctamente, verás que se han creado las tablas blog_user y post en tu base de datos, aunque también se ha creado una tercera tabla llamada alembic_version. No borres ni modifiques esta última, ya que es utilizada por Flask-Migrate para llevar un control del estado de las migraciones.

Aunque te he desgranado los pasos de un us
