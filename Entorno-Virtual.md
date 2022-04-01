# 1.- virtualenv

# 2.- pipenv

### Instalacion 
`python3 -m pip install pipenv`

### activate Virtual environment
    `pipenv shell` 
    or    
    `python3 -m pipenv shell`

### Instalacion de dependencias
    `pipenv install` 
    `pipenv lock -r`
    
### **get server run**
    
    `python manage.py runserver`
    

# 3.- Devcontainer [docker]
    con esta herramienta de trabajo podremos usar nuestro container como espacio de trabajo, para no tener que parar ,  y crear nuevamente la build despues de cada edicion de nuestro proyecto
    
### 1. en el entorno de desarrollo crea una carpeta `.devcontainer` que contendrá los siguientes archivos
### 2. El archivo `devcontainer.json` contiene la inicialización del contenedor por medio de vscode
#### contenido del archivo `devcontainer.json` 
```json
{
  "name": "Devcontainer Config for MarktPlace",

  // Update the 'dockerComposeFile' list if you have more compose files or use different names.
  // The .devcontainer/docker-compose.yml file contains any overrides you need/want to make.
  "dockerComposeFile": ["../docker-compose.yml", "docker-compose.yml"],

  // The 'service' property is the name of the service for the container that VS Code should
  // use. Update this value and .devcontainer/docker-compose.yml to the real service name.
  "service": "django",

  // The optional 'workspaceFolder' property is the path VS Code should open by default when
  // connected. This is typically a file mount in .devcontainer/docker-compose.yml
  "workspaceFolder": "/workspace",

  // Set *default* container specific settings.json values on container create.
  "settings": {
    "python.defaultInterpreterPath": "/usr/local/bin/python", // Para que vs code encuentre los modulos necesarios
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.linting.pylintPath": "/usr/local/bin/pylint",
    "python.languageServer": "Pylance" // Activar autocompletado
  },

  // Add the IDs of extensions you want installed when the container is created.
  "extensions": ["ms-python.python", "VisualStudioExptTeam.vscodeintellicode"],

  "shutdownAction": "stopCompose"
}

```

#### contenido del archivo `docker-compose.yml` 
```json
version: '3.4'
services:
  # Update this to the name of the service you want to work with in your docker-compose.yml file
  django:
    # If you want add a non-root user to your Dockerfile, you can use the "remoteUser"
    # property in devcontainer.json to cause VS Code its sub-processes (terminals, tasks, 
    # debugging) to execute as the user. Uncomment the next line if you want the entire 
    # container to run as this user instead. Note that, on Linux, you may need to 
    # ensure the UID and GID of the container user you create matches your local user. 
    # See https://aka.ms/vscode-remote/containers/non-root for details.
    #
    # user: vscode

    # Uncomment if you want to override the service's Dockerfile to one in the .devcontainer 
    # folder. Note that the path of the Dockerfile and context is relative to the *primary* 
    # docker-compose.yml file (the first in the devcontainer.json "dockerComposeFile"
    # array). The sample below assumes your primary file is in the root of your project.
    #
    # build:
    #   context: .
    #   dockerfile: .devcontainer/Dockerfile

    volumes:
      # Update this to wherever you want VS Code to mount the folder of your project
      - .:/workspace:cached

      # Uncomment the next line to use Docker from inside the container. See https://aka.ms/vscode-remote/samples/docker-from-docker-compose for details.
      # - /var/run/docker.sock:/var/run/docker.sock 

    # Uncomment the next four lines if you will use a ptrace-based debugger like C++, Go, and Rust.
    # cap_add:
    #   - SYS_PTRACE
    # security_opt:
    #   - seccomp:unconfined

    # Overrides default command so things don't shut down after the process ends.
    command: /bin/sh -c "while sleep 1000; do :; done"
```

1.- `"dockerComposeFile":` ⇒ busca la ubicacion de docker-compose
2.- `"service": "django"`, ⇒ define cual de las imagenes de docker-compose
3.- `"workspaceFolder": "/workspace",` ⇒ define cual seran los archivos que tomara en cuentra para actualizarlos en tiempo real
   
### 3. para ejecutar nuestro espacio de trabajo deberas cerrar el vscode y volverlo a abrir y utilizar la siguiente opción
    
    ```
    Reopen in Container
    
    ![Untitled](<https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5e35b0d7-f744-4682-b20e-85c819fde17b/Untitled.png>)
    
    ```
    
### 4. Recuerda ejecutar los comandos omitidos en el Dockrfile


    ```json
    #RUN python -m pip install --upgrade pip
    #RUN python -m pip install -r requirements.txt
    #RUN python3 manage.py makemigrations
    #RUN python3 manage.py migrate
    ```

