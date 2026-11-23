# Auditoría ISO 14001:2015 – Lista de verificación y hallazgos

Aplicación Streamlit para realizar auditorías de Sistemas de Gestión Ambiental según ISO 14001:2015.

## Funciones
- Lista de verificación de las cláusulas 4 a 10 (≈70 preguntas de auditoría).
- Editable: **Cumple / No cumple / Observación / No aplica**, tipo de hallazgo, evidencia y descripción.
- Registro automático de hallazgos y alertas de campos incompletos.
- Resumen con % de cumplimiento por cláusula.
- Exportar a **Excel** y **CSV**; guardar/cargar avance en **JSON**.

## Ejecutar local
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Publicar en streamlit.app
1. Sube esta carpeta a un repositorio de GitHub (`app.py`, `checklist_14001.py`, `requirements.txt`).
2. Entra a https://share.streamlit.io → **New app**.
3. Elige tu repositorio, rama `main` y archivo `app.py` → **Deploy**.

> Los datos viven en la sesión del navegador: descarga el JSON para guardar tu avance.
