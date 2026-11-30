# 📄 PDF Unir — Aplicación Web para Combinar Archivos PDF

**PDF Unir** es una utilidad web ligera e intuitiva desarrollada en **Python** con **Streamlit** y **PyPDF2** que permite cargar múltiples documentos PDF, combinarlos en memoria y descargar el archivo resultante al instante.

---

## Características Principales

- 📂 **Carga Múltiple:** Sube varios archivos `.pdf` de forma simultánea mediante *drag & drop* o selector de archivos.
- ⚡ **Procesamiento en Memoria:** Unión rápida de documentos utilizando flujos binarios (`BytesIO`) y `PdfMerger` sin guardar archivos temporales en disco.
- 📥 **Descarga Directa:** Genera y descarga inmediatamente el archivo combinado (`pdf_unido.pdf`) desde el navegador.
- 🖥️ **Interfaz Limpia:** Experiencia visual minimalista y directa construida con Streamlit.

---

## 🛠️ Stack Tecnológico

- **Lenguaje:** Python 3
- **Interfaz Web:** [Streamlit](https://streamlit.io/) (`1.40.1`)
- **Procesamiento PDF:** [PyPDF2](https://pypdf2.readthedocs.io/) (`3.0.1`)

---

## 🚀 Instalación y Uso Local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/ivaaa546/pdfunir.git
   cd pdfunir
   ```

2. **Instalar las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Ejecutar la aplicación con Streamlit:**
   ```bash
   streamlit run pdfunir.py
   ```
   Abre la dirección que indique la terminal (por defecto [http://localhost:8501](http://localhost:8501)) en tu navegador.
