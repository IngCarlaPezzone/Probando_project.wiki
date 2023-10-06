# Documentación de Django

Este apartado esta hecho para que todos los miembros puedan generar en local el proyecto en Django, puedan instalar los requerimientos necesarios y probarlo.

## Inicialización 

Para empezar se arma un entorno virtual con la finalidad de tener un mejor control de las dependencias y el proyecto pueda ser dockerizado a futuro.

Una vez creado el entorno virtual bajamos en el Django.

~~~
pip install django
pip install dotenv
~~~

Se instala dotenv para poder hacer el manejo de los datos sensibles como las contraseñas y tokens. 

Una vez instalado procedemos a general la aplicación con 

~~~
python manage.py startapp 
~~~

Se crea el proyecto

## Creacion de endpoints

Al trabajar con el modelo MVC (Model, Vista, Controlador), vamos a generar cada endpoint colocando un template(vista), que debe refenciarse en urls.py y en views.py( controlador).add()

## Creacion de templates

Para hacer un template hay que crear un documento html que contenga la información necesaria, de ahi cargar el template base.html

## Creacion de una funcionalidad

Para hacer una nueva funcion hay que ir a **views.py** y ahi hacer la funcion, si esta requiere que la persona este autenticada se coloca el decorador **@login_required** arriba de la funcion. Se debe tomar en cuenta que se requiere retornar como ***return render(request, 'core/pagina.html')***. 

Ejemplo de función:

~~~
def frontpage (request):
    return render(request, 'core/frontpage.html')
~~~

