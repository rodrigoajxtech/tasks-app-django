
Perfeito — segue um guia **de ponta a ponta em blocos**, pensado para **Windows + VS Code**, usando **Django 5.2.5**, **MySQL (Workbench/Server)** e **Bootstrap** no front-end. Cada bloco traz comandos, código e explicações do “porquê” (com referências oficiais quando fizer sentido).

---

# BLOCO 0 — Visão geral e pré-requisitos

**O que vamos construir**  
Um app Django chamado **tasks** (um gerenciador de tarefas com CRUD completo), estilizado com **Bootstrap 5**, usando **MySQL** como banco.

**Por que usar ambiente virtual (não global)?**  
Criar um **ambiente virtual por projeto** isola dependências e evita “quebrar” outros projetos ou a instalação global do Python. Isso é prática recomendada tanto pelo **Python Packaging** (venv + pip) quanto pela própria documentação do Django. citeturn9search7turn0search0

**Compatibilidade do Django 5.2**  
O Django **5.2** (a série da sua versão 5.2.5) suporta **Python 3.10–3.13**. Garanta que você tem uma dessas versões. citeturn11search0turn11search1

**Você vai precisar de**  
- Python 3.10+ (instalado no Windows).  
- MySQL Server + **MySQL Workbench** (para criar DB/usuário).  
- VS Code + extensões **Python** e **Pylance**. citeturn9search2turn9search10turn9search1

---

# BLOCO 1 — Preparar a pasta do projeto e o ambiente virtual (Windows + PowerShell/Terminal VS Code)

1) **Crie uma pasta de trabalho** (onde ficará seu repositório):
```powershell
mkdir C:\Projetos\django-tasks
cd C:\Projetos\django-tasks
```

2) **Crie um ambiente virtual local** (padrão `.venv` dentro do projeto):
```powershell
py -m venv .venv
```
Ative-o:
```powershell
.\.venv\Scripts\Activate.ps1
```
> Se o PowerShell bloquear scripts, ajuste a política **uma única vez** para seu usuário:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
(Motivo: o PowerShell, por segurança, pode impedir a execução de scripts; `RemoteSigned` permite scripts locais.) citeturn9search7turn6search0

3) **Atualize pip e instale dependências base**:
```powershell
python -m pip install --upgrade pip
```

> Por que **venv** e não instalação global/pipenv?  
> - **venv** vem na biblioteca padrão, simples e recomendado pelos guias oficiais.  
> - **pipenv** é opcional (traz `Pipfile`/lockfile e fluxo “all-in-one”), mas **não é requisito** do Django; use se preferir controle de versões de pacote via lockfile. citeturn9search7turn0search0

---

# BLOCO 2 — Instalar Django 5.2.5 e pacotes do projeto

Com o `.venv` **ativo**:
```powershell
python -m pip install "Django==5.2.5" django-environ PyMySQL
```

- **Django**: framework web.  
- **django-environ**: ler variáveis do `.env` de forma prática.  
- **PyMySQL**: driver puro-Python para MySQL (simples de usar no Windows). Precisaremos “registrá-lo” como `MySQLdb` para o Django reconhecê-lo. citeturn0search2turn0search22

> Alternativa: **mysqlclient** (bindings C para `MySQLdb`), muitas vezes mais rápido, mas pode exigir toolchain no Windows; use se preferir/precisar. citeturn0search23

Confirme a versão do Django:
```powershell
python -m django --version
```
> A versão **5.2.5** é um build da série 5.2 (LTS). citeturn11search2

---

# BLOCO 3 — Criar o projeto Django

1) **startproject** (gera estrutura base e `manage.py`):
```powershell
django-admin startproject mysite .
```
A estrutura:
```
mysite/
  __init__.py
  settings.py
  urls.py
  asgi.py
  wsgi.py
manage.py
```
- `manage.py` e `django-admin` são utilitários de linha de comando; `manage.py` aponta para suas settings atuais. citeturn10search1turn10search2

2) **Registrar o PyMySQL como MySQLdb** (para o backend MySQL do Django):
Edite `mysite/__init__.py`:
```python
# mysite/__init__.py
import pymysql
pymysql.install_as_MySQLdb()
```
> O `install_as_MySQLdb()` faz o PyMySQL se comportar como o módulo `MySQLdb` que o backend MySQL do Django espera. citeturn0search2

---

# BLOCO 4 — Criar banco e usuário no MySQL (Workbench/SQL)

Abra o **MySQL Workbench** e execute:

```sql
-- Ajuste nomes/senhas conforme desejar
CREATE DATABASE tasksdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'tasksuser'@'localhost' IDENTIFIED BY 'sua_senha_forte_aqui';

GRANT ALL PRIVILEGES ON tasksdb.* TO 'tasksuser'@'localhost';
FLUSH PRIVILEGES;
```
> Sintaxe oficial: `CREATE USER` / `GRANT`. citeturn3search0turn3search1

---

# BLOCO 5 — Configurar variáveis de ambiente com `django-environ`

1) Crie um arquivo `.env` na raiz do projeto:
```
DEBUG=True
SECRET_KEY=troque_esta_chave_por_uma_aleaT0ria_muito_secreta
DB_NAME=tasksdb
DB_USER=tasksuser
DB_PASSWORD=sua_senha_forte_aqui
DB_HOST=127.0.0.1
DB_PORT=3306
ALLOWED_HOSTS=127.0.0.1,localhost
TIME_ZONE=America/Sao_Paulo
```

2) Ajuste `mysite/settings.py` para usar o `.env`:
```python
# mysite/settings.py
from pathlib import Path
import environ
import os

BASE_DIR = Path(__file__).resolve().parent.parent

env = environ.Env(
    DEBUG=(bool, False),
)
environ.Env.read_env(BASE_DIR / '.env')

DEBUG = env('DEBUG')
SECRET_KEY = env('SECRET_KEY')

ALLOWED_HOSTS = [h.strip() for h in env('ALLOWED_HOSTS', default='').split(',') if h.strip()]

# Internacionalização e fuso
LANGUAGE_CODE = 'pt-br'
TIME_ZONE = env('TIME_ZONE', default='America/Sao_Paulo')
USE_I18N = True
USE_TZ = True  # mantenha True; Django armazena em UTC e converte

# Bootstrap + templates
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],  # pasta global de templates
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

# Arquivos estáticos (Bootstrap via CDN; mas deixe estáticos prontos)
STATIC_URL = 'static/'
STATICFILES_DIRS = [BASE_DIR / 'static']

# Banco de dados MySQL
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',  # backend nativo do Django p/ MySQL
        'NAME': env('DB_NAME'),
        'USER': env('DB_USER'),
        'PASSWORD': env('DB_PASSWORD'),
        'HOST': env('DB_HOST'),
        'PORT': env('DB_PORT'),
        'OPTIONS': {
            'charset': 'utf8mb4',
        },
    }
}

# Apps padrão
INSTALLED_APPS = [
    'django.contrib.admin', 'django.contrib.auth',
    'django.contrib.contenttypes', 'django.contrib.sessions',
    'django.contrib.messages', 'django.contrib.staticfiles',
    # apps do projeto
    'tasks',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'mysite.urls'
WSGI_APPLICATION = 'mysite.wsgi.application'
```
> **Por quê `django-environ`?** Ele centraliza segredos e configurações por ambiente (dev/produção) fora do código, seguindo 12-factor app.  
> **Por quê `ENGINE='django.db.backends.mysql'`?** É o backend oficial do Django para MySQL; com PyMySQL “simulando” MySQLdb. citeturn2search0

---

# BLOCO 6 — Criar o app `tasks` (modelo, migrações e admin)

1) **startapp**:
```powershell
python manage.py startapp tasks
```

2) **Model** básico de tarefas: `tasks/models.py`
```python
from django.db import models

class Task(models.Model):
    title = models.CharField('Título', max_length=200)
    description = models.TextField('Descrição', blank=True)
    is_done = models.BooleanField('Concluída?', default=False)
    created_at = models.DateTimeField('Criada em', auto_now_add=True)
    updated_at = models.DateTimeField('Atualizada em', auto_now=True)

    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Tarefa'
        verbose_name_plural = 'Tarefas'

    def __str__(self):
        return self.title
```

3) **Migrações**:
```powershell
python manage.py makemigrations
python manage.py migrate
```

4) **Registrar no admin** para gerenciar dados rapidamente:
```python
# tasks/admin.py
from django.contrib import admin
from .models import Task

@admin.register(Task)
class TaskAdmin(admin.ModelAdmin):
    list_display = ('title', 'is_done', 'created_at')
    list_filter = ('is_done', 'created_at')
    search_fields = ('title',)
```
> O **Django admin** vem habilitado por padrão e acelera muito o desenvolvimento. Crie um superusuário:  
```powershell
python manage.py createsuperuser
```
Depois acesse `/admin/`. citeturn10search0

---

# BLOCO 7 — URLs, Views e Forms (CRUD completo)

Vamos usar **Class-Based Views genéricas** para ser direto e didático.

1) **Form** com widgets Bootstrap: `tasks/forms.py`
```python
from django import forms
from .models import Task

class TaskForm(forms.ModelForm):
    class Meta:
        model = Task
        fields = ['title', 'description', 'is_done']
        widgets = {
            'title': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Título da tarefa'}),
            'description': forms.Textarea(attrs={'class': 'form-control', 'rows': 4}),
            'is_done': forms.CheckboxInput(attrs={'class': 'form-check-input'}),
        }
```

2) **Views**: `tasks/views.py`
```python
from django.urls import reverse_lazy
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from .models import Task
from .forms import TaskForm

class TaskListView(ListView):
    model = Task
    template_name = 'tasks/task_list.html'
    context_object_name = 'tasks'

class TaskDetailView(DetailView):
    model = Task
    template_name = 'tasks/task_detail.html'
    context_object_name = 'task'

class TaskCreateView(CreateView):
    model = Task
    form_class = TaskForm
    template_name = 'tasks/task_form.html'
    success_url = reverse_lazy('tasks:list')

class TaskUpdateView(UpdateView):
    model = Task
    form_class = TaskForm
    template_name = 'tasks/task_form.html'
    success_url = reverse_lazy('tasks:list')

class TaskDeleteView(DeleteView):
    model = Task
    template_name = 'tasks/task_confirm_delete.html'
    success_url = reverse_lazy('tasks:list')
```

3) **URLs do app**: crie `tasks/urls.py`
```python
from django.urls import path
from .views import (
    TaskListView, TaskDetailView, TaskCreateView,
    TaskUpdateView, TaskDeleteView
)

app_name = 'tasks'

urlpatterns = [
    path('', TaskListView.as_view(), name='list'),
    path('nova/', TaskCreateView.as_view(), name='create'),
    path('<int:pk>/', TaskDetailView.as_view(), name='detail'),
    path('<int:pk>/editar/', TaskUpdateView.as_view(), name='update'),
    path('<int:pk>/excluir/', TaskDeleteView.as_view(), name='delete'),
]
```

4) **URLs do projeto**: edite `mysite/urls.py`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('', include('tasks.urls', namespace='tasks')),
    path('admin/', admin.site.urls),
]
```

> Dica: **`manage.py`** é a porta de entrada para tudo — startapp, migrate, runserver etc. citeturn10search1

---

# BLOCO 8 — Templates + Bootstrap 5 (CDN)

1) Estrutura de templates:
```
templates/
  base.html
  tasks/
    task_list.html
    task_form.html
    task_detail.html
    task_confirm_delete.html
```

2) **`templates/base.html`** (inclui Bootstrap via CDN oficial; Navbar e mensagens):
```html
<!doctype html>
<html lang="pt-br" data-bs-theme="light">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}Tasks{% endblock %}</title>
    <!-- Bootstrap CSS (CDN oficial) -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  </head>
  <body>
    <nav class="navbar navbar-expand-lg bg-body-tertiary mb-4">
      <div class="container">
        <a class="navbar-brand" href="{% url 'tasks:list' %}">Tasks</a>
        <div class="ms-auto">
          <a class="btn btn-primary" href="{% url 'tasks:create' %}">Nova tarefa</a>
        </div>
      </div>
    </nav>

    <main class="container">
      {% if messages %}
        <div class="my-2">
          {% for message in messages %}
            <div class="alert alert-{{ message.tags }} mb-2">{{ message }}</div>
          {% endfor %}
        </div>
      {% endif %}
      {% block content %}{% endblock %}
    </main>

    <!-- Bootstrap JS bundle (inclui Popper) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```
> Os links acima seguem o **CDN recomendado** pelas docs do Bootstrap 5 (jsDelivr). citeturn8search2turn8search3

3) **`templates/tasks/task_list.html`**
```html
{% extends "base.html" %}
{% block title %}Minhas tarefas{% endblock %}
{% block content %}
  <h1 class="h3 mb-3">Minhas tarefas</h1>

  {% if tasks %}
    <div class="list-group">
      {% for t in tasks %}
        <a class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
           href="{% url 'tasks:detail' t.pk %}">
          <div>
            <strong>{{ t.title }}</strong>
            <div class="small text-body-secondary">
              Criada em {{ t.created_at|date:"d/m/Y H:i" }}
            </div>
          </div>
          <span class="badge {% if t.is_done %}text-bg-success{% else %}text-bg-secondary{% endif %}">
            {% if t.is_done %}Concluída{% else %}Pendente{% endif %}
          </span>
        </a>
      {% endfor %}
    </div>
  {% else %}
    <div class="alert alert-info">Nenhuma tarefa por aqui. Que tal criar a primeira?</div>
  {% endif %}
{% endblock %}
```

4) **`templates/tasks/task_form.html`**
```html
{% extends "base.html" %}
{% block title %}{{ view.object|default:'Nova tarefa' }}{% endblock %}
{% block content %}
  <h1 class="h4 mb-3">{% if view.object %}Editar{% else %}Nova{% endif %} tarefa</h1>

  <form method="post" novalidate>
    {% csrf_token %}

    <div class="mb-3">
      <label class="form-label">Título</label>
      {{ form.title }}
      {% for e in form.title.errors %}<div class="invalid-feedback d-block">{{ e }}</div>{% endfor %}
    </div>

    <div class="mb-3">
      <label class="form-label">Descrição</label>
      {{ form.description }}
      {% for e in form.description.errors %}<div class="invalid-feedback d-block">{{ e }}</div>{% endfor %}
    </div>

    <div class="form-check mb-3">
      {{ form.is_done }}
      <label class="form-check-label">Concluída?</label>
    </div>

    <button class="btn btn-primary">Salvar</button>
    <a class="btn btn-outline-secondary" href="{% url 'tasks:list' %}">Cancelar</a>
  </form>
{% endblock %}
```

5) **`templates/tasks/task_detail.html`**
```html
{% extends "base.html" %}
{% block title %}{{ task.title }}{% endblock %}
{% block content %}
  <h1 class="h4 mb-3">{{ task.title }}</h1>
  <p class="text-body-secondary small">
    Criada em {{ task.created_at|date:"d/m/Y H:i" }} — Atualizada em {{ task.updated_at|date:"d/m/Y H:i" }}
  </p>
  {% if task.description %}<p>{{ task.description|linebreaks }}</p>{% endif %}
  <p>
    Status:
    <span class="badge {% if task.is_done %}text-bg-success{% else %}text-bg-secondary{% endif %}">
      {% if task.is_done %}Concluída{% else %}Pendente{% endif %}
    </span>
  </p>

  <a class="btn btn-secondary" href="{% url 'tasks:update' task.pk %}">Editar</a>
  <a class="btn btn-outline-danger" href="{% url 'tasks:delete' task.pk %}">Excluir</a>
  <a class="btn btn-link" href="{% url 'tasks:list' %}">Voltar</a>
{% endblock %}
```

6) **`templates/tasks/task_confirm_delete.html`**
```html
{% extends "base.html" %}
{% block title %}Excluir tarefa{% endblock %}
{% block content %}
  <h1 class="h4 mb-3">Excluir tarefa</h1>
  <p>Tem certeza que deseja excluir <strong>{{ object.title }}</strong>?</p>
  <form method="post">
    {% csrf_token %}
    <button class="btn btn-danger">Confirmar exclusão</button>
    <a class="btn btn-secondary" href="{% url 'tasks:list' %}">Cancelar</a>
  </form>
{% endblock %}
```

---

# BLOCO 9 — Rodar o servidor e validar

1) **Executar**:
```powershell
python manage.py runserver
```
Abra `http://127.0.0.1:8000/`. (Você também pode especificar porta, ex.: `runserver 5000`.) citeturn10search9

2) Acesse `http://127.0.0.1:8000/admin/` para testar o **admin** com seu superusuário. citeturn10search0

---

# BLOCO 10 — Configurar o VS Code para trabalhar confortável

1) **Extensões**  
- **Python** (Microsoft): recursos de debug, linting, testes e integração com ambientes.  
- **Pylance**: inteligência/auto-complete de alta performance.  
Instale ambas pela aba de extensões do VS Code. citeturn9search10turn9search1

2) **Selecionar o interpretador do projeto**  
No VS Code, `Ctrl+Shift+P` → **Python: Select Interpreter** → escolha o Python de **.venv** (o VS Code detecta automaticamente). citeturn9search0

3) **Debug com Django**  
Adicione `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Django: runserver",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}\\manage.py",
      "args": ["runserver"],
      "django": true,
      "console": "integratedTerminal",
      "justMyCode": true,
      "envFile": "${workspaceFolder}\\.env"
    }
  ]
}
```
> O tutorial oficial do VS Code para Django também mostra como rodar e depurar o `manage.py runserver`. citeturn10search9

---

# BLOCO 11 — Arquivos auxiliares: `requirements.txt`, `.gitignore` e `static`

1) **requirements.txt**  
Gere um arquivo para reproduzir o ambiente:
```powershell
pip freeze > requirements.txt
```
Exemplo (resumo esperado):
```
Django==5.2.5
django-environ==...
PyMySQL==...
```

2) **.gitignore** (crie na raiz):
```
# Python / Django
__pycache__/
*.pyc
*.pyo
*.pyd
*.sqlite3
*.log

# Ambiente virtual
.venv/

# Django
staticfiles/
media/

# VS Code
.vscode/
```

3) **Pasta de estáticos**  
Já deixamos `static/` no settings. Você pode adicionar um pequeno CSS próprio em `static/site.css` e referenciá-lo no `base.html`:
```html
<link rel="stylesheet" href="{% static 'site.css' %}">
```
> Lembre-se de adicionar `{% load static %}` no topo do `base.html` se usar estáticos locais.

---

# BLOCO 12 — O que exatamente usamos de Python/Django (e por quê)

- **Python + venv**: ambiente isolado por projeto, recomendado pelo guia oficial; ativa binários `python`/`pip` da venv. citeturn9search7  
- **pip**: gerenciador de pacotes.  
- **Django**: framework que fornece **ORM**, **templates**, **URLs**, **views**, **admin**, **migrations**, **dev server**.  
- **`django-admin`/`manage.py`**: CLI do Django para tarefas (startproject, startapp, migrate, runserver, createsuperuser etc.). citeturn10search1  
- **Models/Migrations**: classe `Task` → migrações geradas com `makemigrations` e aplicadas com `migrate`.  
- **Admin**: painel de gerenciamento gerado automaticamente a partir dos models. citeturn10search0  
- **Class-Based Views genéricas**: `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView` para CRUD com menos código.  
- **Forms**: `ModelForm` para gerar formulários alinhados ao model; widgets configurados com classes Bootstrap.  
- **Templates**: sistema de templates do Django com herança (`base.html`) e filtros (`date`, `linebreaks`).  
- **Static files**: servidos em dev pelo `runserver` e coletados em produção via `collectstatic` (fora do escopo aqui).  
- **`django-environ`**: carrega `.env` para manter segredos fora do VCS e alternar configurações por ambiente.  
- **MySQL backend**: `ENGINE='django.db.backends.mysql'` com **PyMySQL** registrado como `MySQLdb`. citeturn2search0turn0search2  
- **Bootstrap 5 (CDN)**: CSS/JS produtivos sem build-step, recomendado nas “Quick Start” das docs. citeturn8search2  
- **VS Code + Python + Pylance**: seleção de interpretador, IntelliSense e debug integrados. citeturn9search2turn9search0

---

# BLOCO 13 — Testes rápidos no Admin e fluxo de uso

1) Rode `python manage.py runserver`.  
2) Entre em `/admin/`, crie algumas **Tasks**.  
3) Vá à home (`/`) para ver a **lista**, detalhe, editar e excluir.  
> O admin agiliza muito validar modelos e dados no início do projeto. citeturn10search0

---

# BLOCO 14 — Erros comuns e como resolver

- **`django.db.utils.OperationalError: (1045, "Access denied...")`**  
  Verifique usuário/senha/host em `.env` e privilégios (rode novamente `GRANT` no Workbench). citeturn3search1  
- **`No module named MySQLdb`** mesmo com PyMySQL instalado  
  Confirme o snippet em `mysite/__init__.py` com `pymysql.install_as_MySQLdb()`. citeturn0search2  
- **Ativação do venv bloqueada** no PowerShell  
  Execute `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` e reabra o terminal. citeturn6search0  
- **Versão do Python incompatível**  
  Garanta Python 3.10–3.13 para Django 5.2.x. citeturn11search1

---

# BLOCO 15 — Próximos passos (ideias de evolução)

- Paginação/Busca na lista de tarefas.  
- Autenticação (login/logout) e associação de tarefas por usuário. citeturn10search13  
- Mensageria de sucesso/erro (já há placeholders) e **tests** com `pytest`/`unittest`.  
- Deploy (Render/Heroku/Docker) e **collectstatic**. (Veja guias de deploy quando for a hora.) citeturn10search14

---

# BÔNUS — Script de “bootstrap” do projeto (opcional)

Se quiser repetir esse setup facilmente, salve os comandos principais num `.ps1` (PowerShell) ou num README.

---

### Perguntas frequentes (FAQ)

1. **Preciso mesmo de ambiente virtual?**  
   Sim. Isola dependências, evita conflitos e segue a recomendação oficial. citeturn9search7

2. **Por que PyMySQL em vez de mysqlclient?**  
   No Windows, o PyMySQL costuma ser mais simples (puro Python). `mysqlclient` é ótimo/performático, mas pode exigir toolchain; use se preferir. citeturn0search23

3. **Posso usar `.env` em produção?**  
   Sim, mas **não** faça commit do `.env`. Em produção, defina variáveis de ambiente ou injete o arquivo de forma segura.

4. **Onde entra o Bootstrap no Django?**  
   Pelo **template base** (`base.html`) via CDN, e compondo classes nos widgets do `ModelForm`. citeturn8search2

5. **Qual comando liga o servidor de desenvolvimento?**  
   `python manage.py runserver` (padrão porta 8000; pode alterar). citeturn10search9

---

### 5 pontos relevantes deste guia

- Isolamento do ambiente com **venv** e configuração via **`.env`**. citeturn9search7  
- Integração **Django + MySQL** usando **PyMySQL** como `MySQLdb`. citeturn2search0turn0search2  
- CRUD completo com **CBVs** e formulários **Bootstrap**.  
- Estrutura de **templates** com herança e componentes reutilizáveis.  
- **VS Code** ajustado ao `.venv` e debug com `launch.json`. citeturn9search0turn10search9

---

Se quiser, eu também posso **gerar um zip** com a estrutura mínima do projeto já pronta (arquivos `settings.py`, `urls.py`, app `tasks`, templates Bootstrap, `.env.example`, etc.) para você baixar e começar a rodar imediatamente — é só dizer 👍
