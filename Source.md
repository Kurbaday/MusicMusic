# MusicMusic source

[Download the runnable project](MusicMusic-source.zip)

## examapp/forms.py

```python
from django import forms
from django.contrib.auth import get_user_model
from .models import Album

User = get_user_model()

class AlbumCreateForm(forms.ModelForm):
    class Meta:
        model = Album
        fields = ['title', 'artist', 'genre', 'price', 'stock', 'publisher']

class BasketAddForm(forms.Form):
    quantity = forms.IntegerField(min_value=1, label="Quantity")

class UserSignupForm(forms.ModelForm):
    password = forms.CharField(widget=forms.PasswordInput)

    class Meta:
        model = User
        fields = ['username', 'email', 'password']

    def save(self, commit=True):
        user = super().save(commit=False)
        user.set_password(self.cleaned_data['password'])
        if commit:
            user.save()
        return user

```

## examapp/models.py

```python
from django.conf import settings
from django.db import models

class Genre(models.Model):
    name = models.CharField(max_length=100, unique=True)

    def __str__(self):
        return self.name

class Album(models.Model):
    title     = models.CharField(max_length=200)
    artist    = models.CharField(max_length=200)
    genre     = models.ForeignKey(Genre, on_delete=models.CASCADE, related_name='albums')
    price     = models.DecimalField(max_digits=8, decimal_places=2)
    stock     = models.PositiveIntegerField(default=0)
    publisher = models.CharField(max_length=200)

    def __str__(self):
        return f"{self.title} by {self.artist}"

class BasketItem(models.Model):
    user     = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    album    = models.ForeignKey(Album, on_delete=models.CASCADE)
    quantity = models.PositiveIntegerField(default=1)

    class Meta:
        unique_together = ('user', 'album')

    def __str__(self):
        return f"{self.quantity} × {self.album.title}"

```

## ca298exam/urls.py

```python
from django.contrib import admin
from django.urls import path, include
from django.contrib.auth import views as auth_views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('login/',  auth_views.LoginView.as_view(template_name='login.html'), name='login'),
    path('logout/', auth_views.LogoutView.as_view(next_page='/'),    name='logout'),
    path('', include('examapp.urls')),
]

```

## examapp/urls.py

```python
from django.urls import path
from . import views

urlpatterns = [
    # Home / list all albums
    path('', views.album_list, name='album_list'),

    # Detail view for a single album
    path('album/<int:album_id>/', views.album_detail, name='album_detail'),

    path('album/<int:album_id>/edit/', views.edit_album, name='edit_album'),

    # Albums by genre
    path('genre/<str:genre_name>/', views.genre_albums, name='genre_albums'),

    # Add a new album (staff only)
    path('albums/add/', views.create_album, name='create_album'),

    # Add an album to the basket
    path('album/<int:album_id>/add/', views.album_add_to_basket, name='album_add_to_basket'),

    # View basket
    path('basket/', views.basket_view, name='basket'),

    path('checkout/', views.checkout, name='checkout'),

    # Authentication
    path('signup/', views.user_signup, name='signup'),
    path('login/',  views.user_login,  name='login'),
    path('logout/', views.user_logout, name='logout'),
]

```

## examapp/views.py

```python
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth import login, logout
from django.contrib.auth.forms import AuthenticationForm
from django.contrib.auth.decorators import login_required, user_passes_test
from django.contrib import messages
from django.shortcuts import redirect
from .models import Album, Genre, BasketItem
from .forms  import AlbumCreateForm, BasketAddForm, UserSignupForm


def album_list(request):
    albums = Album.objects.all()
    return render(request, 'album_list.html', {'albums': albums})


def album_detail(request, album_id):
    album = get_object_or_404(Album, pk=album_id)
    form = BasketAddForm()
    error = None

    if request.method == 'POST':
        form = BasketAddForm(request.POST)
        if form.is_valid():
            qty = form.cleaned_data['quantity']
            if album.stock >= qty:
                item, created = BasketItem.objects.get_or_create(
                    user=request.user,
                    album=album,
                    defaults={'quantity': qty}
                )
                if not created:
                    item.quantity += qty
                    item.save()
                album.stock -= qty
                album.save()
                return redirect('basket')
            else:
                error = "Not enough stock."

    return render(request, 'album_detail.html', {
        'album': album,
        'form': form,
        'error': error
    })


def genre_albums(request, genre_name):
    genre = get_object_or_404(Genre, name__iexact=genre_name)
    albums = Album.objects.filter(genre=genre)
    return render(request, 'genre_albums.html', {
        'albums': albums,
        'genre': genre
    })


@login_required
def basket_view(request):
    items = BasketItem.objects.filter(user=request.user).select_related("album")
    return render(request, "basket.html", {"items": items})




@login_required
def album_add_to_basket(request, album_id):
    album = get_object_or_404(Album, pk=album_id)

    # guard rails
    if album.stock < 1:
        messages.warning(request, "Out of stock.")
        return redirect('album_detail', album_id=album.id)

    # add or bump quantity
    item, created = BasketItem.objects.get_or_create(
        user=request.user,
        album=album,
        defaults={'quantity': 1}
    )
    if not created:
        item.quantity += 1
        item.save()

    # reduce stock
    album.stock -= 1
    album.save(update_fields=['stock'])

    messages.success(request, f"Added {album.title} to your basket.")
    return redirect('basket')



@user_passes_test(lambda u: u.is_staff)
def create_album(request):
    if request.method == 'POST':
        form = AlbumCreateForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('album_list')
    else:
        form = AlbumCreateForm()
    return render(request, 'create_album.html', {'form': form})


def user_signup(request):
    if request.method == 'POST':
        form = UserSignupForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            return redirect('album_list')
    else:
        form = UserSignupForm()
    return render(request, 'user_signup.html', {'form': form})


def user_login(request):
    if request.method == 'POST':
        form = AuthenticationForm(request, data=request.POST)
        if form.is_valid():
            login(request, form.get_user())
            # redirect to 'next' if present, else to album_list
            next_url = request.GET.get("next") or request.POST.get("next") or 'album_list'
            return redirect(next_url)
    else:
        form = AuthenticationForm()
    return render(request, 'login.html', {'form': form})


@login_required
def user_logout(request):
    if request.method == "POST":
        logout(request)
        return redirect('login')
    return redirect('album_list')  # fallback if someone tries GET

def checkout(request):
    if not request.user.is_authenticated:
        messages.error(request, "You must be logged in to checkout.")
        return redirect("login")

    basket_items = BasketItem.objects.filter(user=request.user)

    if not basket_items.exists():
        messages.warning(request, "Your basket is empty, add items before checking out.")
        return redirect("basket")

    # Normal checkout process goes here
    total_price = sum(item.album.price * item.quantity for item in basket_items)

    # Clear basket after checkout
    basket_items.delete()
    messages.success(request, f"Purchase successful! You spent ${total_price:.2f}.")
    return redirect("album_list")


@login_required
@user_passes_test(lambda u: u.is_staff)
def edit_album(request, album_id):
    album = get_object_or_404(Album, pk=album_id)
    if request.method == 'POST':
        form = AlbumCreateForm(request.POST, instance=album)
        if form.is_valid():
            form.save()
            return redirect('album_detail', album_id=album.id)
    else:
        form = AlbumCreateForm(instance=album)
    return render(request, 'edit_album.html', {'form': form, 'album': album})

```

## examapp/migrations/0001_initial.py

```python
# Generated by Django 5.1.6 on 2025-09-11 12:31

import django.db.models.deletion
from django.conf import settings
from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = [
        migrations.swappable_dependency(settings.AUTH_USER_MODEL),
    ]

    operations = [
        migrations.CreateModel(
            name='Genre',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('name', models.CharField(max_length=100, unique=True)),
            ],
        ),
        migrations.CreateModel(
            name='Album',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('title', models.CharField(max_length=200)),
                ('artist', models.CharField(max_length=200)),
                ('price', models.DecimalField(decimal_places=2, max_digits=8)),
                ('stock', models.PositiveIntegerField(default=0)),
                ('publisher', models.CharField(max_length=200)),
                ('genre', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='albums', to='examapp.genre')),
            ],
        ),
        migrations.CreateModel(
            name='BasketItem',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('quantity', models.PositiveIntegerField(default=1)),
                ('album', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, to='examapp.album')),
                ('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, to=settings.AUTH_USER_MODEL)),
            ],
            options={
                'unique_together': {('user', 'album')},
            },
        ),
    ]

```

## examapp/migrations/0002_seed_data.py

```python
from django.db import migrations

def seed_data(apps, schema_editor):
    Genre = apps.get_model('examapp', 'Genre')
    Album = apps.get_model('examapp', 'Album')

    genres_albums = {
        "Rock": [
            ("Abbey Road", "The Beatles", "Apple Records", 12.99),
            ("Dark Side of the Moon", "Pink Floyd", "Harvest Records", 14.99),
            ("Back in Black", "AC/DC", "Atlantic Records", 11.99),
            ("Led Zeppelin IV", "Led Zeppelin", "Atlantic Records", 13.49),
        ],
        "Pop": [
            ("Thriller", "Michael Jackson", "Epic Records", 15.99),
            ("1989", "Taylor Swift", "Big Machine Records", 13.99),
            ("Future Nostalgia", "Dua Lipa", "Warner Records", 12.49),
        ],
        "Jazz": [
            ("Kind of Blue", "Miles Davis", "Columbia Records", 10.99),
            ("Blue Train", "John Coltrane", "Blue Note Records", 9.99),
            ("Time Out", "The Dave Brubeck Quartet", "Columbia Records", 11.49),
        ],
        "Classical": [
            ("Four Seasons", "Antonio Vivaldi", "Deutsche Grammophon", 8.99),
            ("Requiem", "Mozart", "Philips Records", 9.49),
        ],
        "Hip-Hop": [
            ("The Marshall Mathers LP", "Eminem", "Aftermath Entertainment", 13.99),
            ("To Pimp a Butterfly", "Kendrick Lamar", "Top Dawg Entertainment", 14.49),
            ("Illmatic", "Nas", "Columbia Records", 12.99),
        ],
        "Electronic": [
            ("Random Access Memories", "Daft Punk", "Columbia Records", 13.49),
            ("Play", "Moby", "Mute Records", 11.49),
        ],
        "Metal": [
            ("Master of Puppets", "Metallica", "Elektra Records", 12.99),
            ("Paranoid", "Black Sabbath", "Vertigo Records", 11.99),
        ],
        "Country": [
            ("Golden Hour", "Kacey Musgraves", "MCA Nashville", 10.99),
            ("Red Headed Stranger", "Willie Nelson", "Columbia Records", 9.99),
        ],
        "Reggae": [
            ("Legend", "Bob Marley and the Wailers", "Island Records", 12.49),
            ("Exodus", "Bob Marley and the Wailers", "Island Records", 11.99),
        ],
        "Soul": [
            ("What's Going On", "Marvin Gaye", "Tamla Records", 13.49),
            ("Respect", "Aretha Franklin", "Atlantic Records", 10.49),
        ],
    }

    # Insert genres and albums
    for genre_name, albums in genres_albums.items():
        genre, _ = Genre.objects.get_or_create(name=genre_name)
        for title, artist, publisher, price in albums:
            Album.objects.get_or_create(
                title=title,
                artist=artist,
                publisher=publisher,
                genre=genre,
                price=price,
                stock=50
            )

def unseed_data(apps, schema_editor):
    Genre = apps.get_model('examapp', 'Genre')
    Album = apps.get_model('examapp', 'Album')

    Album.objects.all().delete()
    Genre.objects.all().delete()


class Migration(migrations.Migration):

    dependencies = [
        ('examapp', '0001_initial'),
    ]

    operations = [
        migrations.RunPython(seed_data, reverse_code=unseed_data),
    ]

```

## examapp/admin.py

```python
# from django.contrib import admin
# from django.contrib.auth import get_user_model
# from django.contrib.auth.admin import UserAdmin

# User = get_user_model()

# @admin.register(User)
# class CustomUserAdmin(UserAdmin):
    # model = User
    # list_display = ('email', 'is_staff', 'is_active')
    # ordering = ('email',)
    # fieldsets = (
        # (None, {'fields': ('email', 'password')}),
        # ('Permissions', {'fields': ('is_active','is_staff','is_superuser','groups','user_permissions')}),
        # ('Important dates', {'fields': ('last_login','date_joined')}),
    # )
    # add_fieldsets = (
        # (None, {
            # 'classes': ('wide',),
            # 'fields': ('email','password1','password2','is_staff','is_superuser'),
        # }),
    # )

```

## examapp/templates/album_detail.html

```html
{% extends 'base.html' %}
{% block title %}{{ album.title }}{% endblock %}
{% block content %}
  <h1>{{ album.title }}</h1>
  <p><strong>Artist:</strong> {{ album.artist }}</p>
  <p><strong>Genre:</strong> {{ album.genre.name }}</p>
  <p><strong>Publisher:</strong> {{ album.publisher }}</p>
  <p><strong>Price:</strong> ${{ album.price }}</p>
  <p><strong>Stock:</strong> {{ album.stock }}</p>

  {% if error %}
    <div class="alert alert-danger">{{ error }}</div>
  {% endif %}

  {% if album.stock > 0 %}
    {% if user.is_authenticated %}
      <a href="{% url 'album_add_to_basket' album.id %}" class="btn btn-primary">Add to Basket</a>
    {% else %}
      <div class="alert alert-info">
        Please <a href="{% url 'login' %}">login</a> to add to basket.
      </div>
    {% endif %}
  {% else %}
    <div class="alert alert-warning">Out of stock</div>
  {% endif %}

  {% if user.is_staff %}
    <a href="{% url 'edit_album' album.id %}" class="btn btn-secondary mt-3">Edit Album</a>
  {% endif %}
{% endblock %}

```

## examapp/templates/album_list.html

```html
{% extends 'base.html' %}

{% block title %}All Albums{% endblock %}

{% block content %}
  <h1 class="mb-4">All Albums</h1>

  <ul class="list-group mb-3">
    {% for album in albums %}
      <li class="list-group-item d-flex justify-content-between align-items-center">
        <a class="text-decoration-none" href="{% url 'album_detail' album.id %}">
          {{ album.title }} by {{ album.artist }}
        </a>
        <span>
          {% if album.stock > 0 %}
            ${{ album.price }}
            <span class="badge bg-secondary ms-2">Stock: {{ album.stock }}</span>
          {% else %}
            <span class="badge bg-danger">Out of stock</span>
          {% endif %}
        </span>
      </li>
    {% empty %}
      <li class="list-group-item">No albums available.</li>
    {% endfor %}
  </ul>
{% endblock %}

```

## examapp/apps.py

```python
from django.apps import AppConfig


class ExamappConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "examapp"

```

## ca298exam/asgi.py

```python
"""
ASGI config for ca298exam project.

It exposes the ASGI callable as a module-level variable named ``application``.

For more information on this file, see
https://docs.djangoproject.com/en/4.1/howto/deployment/asgi/
"""

import os

from django.core.asgi import get_asgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "ca298exam.settings")

application = get_asgi_application()

```

## examapp/templates/base.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>{% block title %}MusicMusic{% endblock %}</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css"
    rel="stylesheet">
  {% block extra_head %}{% endblock %}
</head>
<body class="bg-light">

<nav class="navbar navbar-expand-lg navbar-dark bg-dark mb-4">
  <div class="container-fluid">
    <a class="navbar-brand" href="{% url 'album_list' %}">MusicMusic</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
            data-bs-target="#nav" aria-controls="nav" aria-expanded="false">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="nav">
      <ul class="navbar-nav me-auto">
        <li class="nav-item"><a class="nav-link" href="{% url 'album_list' %}">All Albums</a></li>
        {% for g in Genre.objects.all %}
          <li class="nav-item">
            <a class="nav-link" href="{% url 'genre_albums' g.id %}">{{ g.name }}</a>
          </li>
        {% endfor %}
        {% if user.is_staff %}
          <li class="nav-item"><a class="nav-link" href="{% url 'create_album' %}">Add Album</a></li>
        {% endif %}
        <li class="nav-item"><a class="nav-link" href="{% url 'basket' %}">Basket</a></li>
      </ul>
      <ul class="navbar-nav">
        {% if user.is_authenticated %}
          <li class="nav-item">
            <form method="post" action="{% url 'logout' %}">
              {% csrf_token %}
              <button type="submit" class="btn btn-link nav-link" style="padding:0;">Logout</button>
            </form>
          </li>
        {% else %}
          <li class="nav-item"><a class="nav-link" href="{% url 'login' %}">Login</a></li>
          <li class="nav-item"><a class="nav-link" href="{% url 'signup' %}">Signup</a></li>
        {% endif %}
      </ul>
    </div>
  </div>
</nav>

<div class="container">{% block content %}{% endblock %}</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
{% block extra_js %}{% endblock %}
</body>
</html>

```

## examapp/templates/basket.html

```html
{% extends 'base.html' %}
{% block title %}Your Basket{% endblock %}

{% block content %}
  <h1>Your Basket</h1>

  {% if items|length == 0 %}
    <div class="alert alert-info">Your basket is empty.</div>
    <a href="{% url 'album_list' %}" class="btn btn-secondary">Continue Shopping</a>
  {% else %}
    <ul class="list-group mb-3">
      {% for item in items %}
        <li class="list-group-item d-flex justify-content-between align-items-center">
          <div>{{ item.quantity }} × {{ item.album.title }}</div>
          <div>${{ item.album.price }}</div>
        </li>
      {% endfor %}
    </ul>

    <form action="{% url 'checkout' %}" method="post">
      {% csrf_token %}
      <button type="submit" class="btn btn-primary">Proceed to Checkout</button>
    </form>
  {% endif %}
{% endblock %}

```

## examapp/templates/checkout.html

```html
{% extends "base.html" %}
{% block title %}Checkout{% endblock %}
{% block content %}
  <h1>Checkout</h1>
  {% if items %}
    <ul class="list-group mb-3">
      {% for item in items %}
        <li class="list-group-item d-flex justify-content-between align-items-center">
          {{ item.quantity }} × {{ item.album.title }}
          <span>${{ item.album.price }}</span>
        </li>
      {% endfor %}
    </ul>
    <h4>Total: ${{ total }}</h4>
    <form method="post">
      {% csrf_token %}
      <button type="submit" class="btn btn-success">Confirm Purchase</button>
    </form>
  {% else %}
    <p>Your basket is empty.</p>
  {% endif %}
{% endblock %}

```

## examapp/templates/checkout_success.html

```html
{% extends "base.html" %}
{% block title %}Order Complete{% endblock %}
{% block content %}
  <h1>Thank you for your order!</h1>
  <p>You paid <strong>${{ total }}</strong>.</p>
  <a href="{% url 'album_list' %}" class="btn btn-primary">Continue Shopping</a>
{% endblock %}

```

## examapp/templates/create_album.html

```html
{% extends 'base.html' %}
{% block title %}{% if edit %}Edit{% else %}Add{% endif %} Album{% endblock %}
{% block content %}
  <h1>{% if edit %}Edit{% else %}Add{% endif %} Album</h1>
  <form method="post" novalidate>
    {% csrf_token %}
    {{ form.non_field_errors }}
    {% for field in form %}
      <div class="mb-3">
        {{ field.label_tag }}  
        {{ field }}
        {{ field.errors }}
      </div>
    {% endfor %}
    <button type="submit" class="btn btn-success">
      {% if edit %}Save Changes{% else %}Create Album{% endif %}
    </button>
  </form>
{% endblock %}

```

## examapp/templates/edit_album.html

```html
{% extends "base.html" %}

{% block content %}
  <h2>Edit Album: {{ album.title }}</h2>
  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit" class="btn btn-success">Save Changes</button>
  </form>
{% endblock %}

```

## examapp/templates/genre_albums.html

```html
{% extends 'base.html' %}
{% block title %}{{ genre.name }} Albums{% endblock %}
{% block content %}
  <h1>Genre: {{ genre.name }}</h1>
  {% if albums %}
    <ul class="list-group">
      {% for album in albums %}
        <li class="list-group-item">
          <a href="{% url 'album_detail' album.id %}">{{ album.title }}</a>
           — {{ album.artist }} (${{ album.price }})
        </li>
      {% endfor %}
    </ul>
  {% else %}
    <div class="alert alert-secondary">No albums in this genre.</div>
  {% endif %}
{% endblock %}

```

## examapp/templates/login.html

```html
{% extends 'base.html' %}
{% block title %}Login{% endblock %}
{% block content %}
  <h1>Login</h1>
  <form method="post">
    {% csrf_token %}
    <!-- keep track of ?next=/some/path -->
    <input type="hidden" name="next" value="{{ request.GET.next }}">
    
    {{ form.non_field_errors }}
    
    <div class="mb-3">
      {{ form.username.label_tag }} {{ form.username }}
    </div>
    <div class="mb-3">
      {{ form.password.label_tag }} {{ form.password }}
    </div>
    
    <button type="submit" class="btn btn-primary">Login</button>
  </form>
{% endblock %}

```

## manage.py

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys


def main():
    """Run administrative tasks."""
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "ca298exam.settings")
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)


if __name__ == "__main__":
    main()

```

## ca298exam/settings.py

```python
"""
Django settings for ca298exam project.

Generated by 'django-admin startproject' using Django 4.1.5.

For more information on this file, see
https://docs.djangoproject.com/en/4.1/topics/settings/

For the full list of settings and their values, see
https://docs.djangoproject.com/en/4.1/ref/settings/
"""

from pathlib import Path

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/4.1/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
import os
SECRET_KEY = os.environ['DJANGO_SECRET_KEY']

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = ["127.0.0.1", "localhost"]


# Application definition

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "examapp",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "ca298exam.urls"

# If you ever use a custom User model, uncomment this and update accordingly
# AUTH_USER_MODEL = "examapp.User"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.debug",
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

WSGI_APPLICATION = "ca298exam.wsgi.application"


# Database
# https://docs.djangoproject.com/en/4.1/ref/settings/#databases

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}


# Password validation
# https://docs.djangoproject.com/en/4.1/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        "NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator",
    },
    {
        "NAME": "django.contrib.auth.password_validation.MinimumLengthValidator",
    },
    {
        "NAME": "django.contrib.auth.password_validation.CommonPasswordValidator",
    },
    {
        "NAME": "django.contrib.auth.password_validation.NumericPasswordValidator",
    },
]


# Internationalization
# https://docs.djangoproject.com/en/4.1/topics/i18n/

LANGUAGE_CODE = "en-us"

TIME_ZONE = "UTC"

USE_I18N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.1/howto/static-files/

STATIC_URL = "static/"


# Default primary key field type
# https://docs.djangoproject.com/en/4.1/ref/settings/#default-auto-field

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"


# -------------------------------
# Authentication redirect settings
# -------------------------------

# Where @login_required redirects to
LOGIN_URL = "/login/"

# Where to go after successful login
LOGIN_REDIRECT_URL = "/"

# Where to go after logout
LOGOUT_REDIRECT_URL = "/"

```

## examapp/tests.py

```python
from django.test import TestCase

# Create your tests here.

```

## examapp/templates/thank_you.html

```html
{% extends 'base.html' %}
{% block title %}Thank You{% endblock %}
{% block content %}
  <div class="alert alert-success">
    Thank you for your purchase!
  </div>
  <a href="{% url 'album_list' %}" class="btn btn-secondary">View All Albums</a>
{% endblock %}

```

## examapp/templates/user_signup.html

```html
{% extends 'base.html' %}

{% block title %}
    User Signup
{% endblock %}

{%  block content %}
    <form action="." method="POST">
    {% csrf_token %}
    {{ form.as_table }}
    <button type="submit">SUBMIT</button>
    </form>
{%  endblock %}
```

## ca298exam/wsgi.py

```python
"""
WSGI config for ca298exam project.

It exposes the WSGI callable as a module-level variable named ``application``.

For more information on this file, see
https://docs.djangoproject.com/en/4.1/howto/deployment/wsgi/
"""

import os

from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "ca298exam.settings")

application = get_wsgi_application()

```

