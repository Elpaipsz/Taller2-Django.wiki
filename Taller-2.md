Este documento contiene las evidencias del Taller 2 de la materia ST0251 (2025-2).
Se desarrolló un proyecto Django para gestionar películas, aplicando el patrón MVT, consultas con ORM, manejo de plantillas, archivos estáticos y generación de gráficas.

## 1️⃣ Creación del proyecto y aplicación

* Se creó el proyecto `peliculas` y la aplicación `app_peliculas`.
* Configuración inicial en `settings.py`.
* Ejecución del servidor de desarrollo.

`django-admin startproject peliculas`
`cd peliculas`
`python manage.py startapp app_peliculas`

## 2️⃣ Modelo `Pelicula`

Se definió el modelo en `models.py`:

```python
class Pelicula(models.Model):
    titulo = models.CharField(max_length=100, verbose_name="Título")
    director = models.CharField(max_length=100, verbose_name="Director")
    anio = models.IntegerField(verbose_name="Año")

    def __str__(self):
        return f"{self.titulo} ({self.anio})"


* Migraciones ejecutadas
* Registro en el admin de Django

## 3️⃣ Formularios y Vistas

Se creó un formulario en `forms.py`:

class PeliculaForm(forms.ModelForm):
    class Meta:
        model = Pelicula
        fields = ["titulo", "director", "anio"]


