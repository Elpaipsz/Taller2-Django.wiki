Este documento contiene las evidencias del Taller 2 de la materia ST0251 (2025-2).
Se desarrolló un proyecto Django para gestionar películas, aplicando el patrón MVT, consultas con ORM, manejo de plantillas, archivos estáticos y generación de gráficas.

## 1️⃣ Creación del proyecto y aplicación

* Se creó el proyecto `peliculas` y la aplicación `app_peliculas`.
* Configuración inicial en `settings.py`.
* Ejecución del servidor de desarrollo.

```bash
django-admin startproject peliculas
cd peliculas
python manage.py startapp app_peliculas
```

## 2️⃣ Modelo `Pelicula`

Se definió el modelo en `models.py`:

```python
class Pelicula(models.Model):
    titulo = models.CharField(max_length=100, verbose_name="Título")
    director = models.CharField(max_length=100, verbose_name="Director")
    anio = models.IntegerField(verbose_name="Año")

    def __str__(self):
        return f"{self.titulo} ({self.anio})"
```


* Migraciones ejecutadas
* Registro en el admin de Django

## 3️⃣ Formularios y Vistas

Se creó un formulario en `forms.py`:

```python
class PeliculaForm(forms.ModelForm):
    class Meta:
        model = Pelicula
        fields = ["titulo", "director", "anio"]
```
La vista principal en `views.py`:
```python
def inicio(request):
    if request.method == "POST":
        form = PeliculaForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("inicio")
    else:
        form = PeliculaForm()
    peliculas = Pelicula.objects.all()
    return render(request, "app_peliculas/inicio.html", {"form": form, "peliculas": peliculas})
```

## 4️⃣ Plantillas y Herencia

Se implementó `base.html` para heredar estructura (navbar, estilos, etc.)
Ejemplo `inicio.html`:

```html
{% extends 'base.html' %}

{% block content %}
  <h2>Registro de Películas</h2>
  <form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Guardar</button>
  </form>
  
  <h3>Listado de Películas</h3>
  <ul>
    {% for pelicula in peliculas %}
      <li>{{ pelicula.titulo }} - {{ pelicula.director }} ({{ pelicula.anio }})</li>
    {% endfor %}
  </ul>
{% endblock %}
```

## 5️⃣ Consultas avanzadas con ORM

Ejemplos de consultas en `views.py`:

```python
peliculas_recientes = Pelicula.objects.filter(anio__gte=2000)
conteo_directores = Pelicula.objects.values("director").annotate(total=Count("id"))
```

## 6️⃣ Archivos estáticos (CSS)

Se creó `static/app_peliculas/style.css` con estilos aplicados en las plantillas.

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
}

h2 {
    color: #063052;
}

```

## 7️⃣ Gráficas con Matplotlib

Vista para generar gráfica de películas por director:
```python
import matplotlib.pyplot as plt
import io, base64
from django.http import HttpResponse
from django.db.models import Count

def grafico(request):
    data = Pelicula.objects.values("director").annotate(total=Count("id"))
    directores = [d["director"] for d in data]
    totales = [d["total"] for d in data]

    plt.bar(directores, totales, color="green")
    plt.xlabel("Director")
    plt.ylabel("Cantidad de películas")

    buffer = io.BytesIO()
    plt.savefig(buffer, format="png")
    buffer.seek(0)
    image_png = buffer.getvalue()
    buffer.close()

    grafico_base64 = base64.b64encode(image_png).decode("utf-8")
    return HttpResponse(f"<img src='data:image/png;base64,{grafico_base64}'/>")
```

## 8️⃣ Final

El sistema permite:

* Registrar películas
* Listarlas dinámicamente
* Realizar consultas avanzadas
* Aplicar estilos con CSS
* Generar reportes gráficos
* Usar herencia de plantillas

## 🔗 Enlace al repositorio
👉 [Repositorio Taller 2 – Django](https://github.com/Elpaipsz/Taller2-Django)