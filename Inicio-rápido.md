Los siguientes pasos son para instalar Visionic en su ordenador.

### Modo desarrollo

> [!NOTE]
> Asegurarse de tener instalado en su ordenador Git y Python 3.12.8

1. Clona el repositorio:
```bash
git clone https://github.com/MartinMosqueira/TIFVirtualMouse.git
cd TIFVirtualMouse
```

2. Crea y activa un entorno virtual:
```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

3. Instala dependencias:
```bash
pip install -r requirements.txt
```

4. Ejecutar la aplicación:
```bash
python main.py
```

### Modo usuario