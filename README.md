# Minutar V3.5.1 — Actualización del Paquete de Minutado

Versión 3.5.1 de mantenimiento del entorno de minutado audiovisual con diccionarios actualizados y protocolo de uso.

> **Categoría:** Análisis Audiovisual · Distribución Desktop  
> **Stack principal:** Java Runtime (JRE) · Taxonomías de Minutado  
> **Autor:** Daniel San Miguel López  
> **Portfolio:** https://danielsanmiguel.vercel.app

---

## 1. Funcionalidades principales

1. **Revisión estable 3.5.1:**
   - Mantiene la estructura estandarizada de catálogos (`escenas`, `personajes`, `secuencias`, `tramas`, `zonas`, `corner`) y `Protocolo.docx`.

---

## 2. Arquitectura del repositorio

```text
Minutar_V3.5.1/
├── .gitignore
├── Protocolo.docx
├── corner.txt
├── elementos.txt
├── escenas.txt
├── jre/bin/server/Xusage.txt
├── jre/lib/amd64/jvm.cfg
├── jre/lib/jvm.hprof.txt
├── lista_videos.txt
├── pantalla.txt
├── personajes.txt
├── secuencias.txt
├── tramas.txt
└── zonas.txt
```

---

## 3. Puesta en marcha

```bash
# Clonar el repositorio
git clone https://github.com/Dvni9/Minutar_V3.5.1.git
cd Minutar_V3.5.1

# Ejecutar
# Consultar Protocolo.docx y actualizar lista_videos.txt con los vídeos a minutar
```

---

## 4. Tecnologías utilizadas

| Capa | Tecnología | Uso |
|---|---|---|
| Runtime | Java (JRE) | Entorno portable |
| Documentación | Protocolo.docx | Manual de operación |
