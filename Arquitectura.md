<div align="justify">

# Arquitectura de archivos

Las páginas de la web se crearan dentro de la carpeta _pages_, no se van a tratar como componentes. Hay que fijarse en la url de cada página para crear el archivo correspondiente, ejemplo de ello es la página de gastos:
<p align="center">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/de8cfd91-e1c4-4bf2-9622-b30997335255" /> <br /> <br />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/fb155672-b034-4d02-a35d-425d6d247909" />
</p>

---

## 📖 Creación de documentos

Cada archivo correspondiente a una página, tiene tres partes para su correcto funcionamiento. Estas se separan mediante tres guiones (---) dejando clara la separación entre las estructuras. 

Se sigue un orden preciso en el archivo para que no aparezcan errores, empezando por _TypeScript_, siguiento por _HTML_ y al final _CSS_. El _CSS_ se puede implementar sin la separación mediante el uso de la etiqueta _<style></style>_, igual que si necesitamos algo de lógica dentro del main usaremos la etiqueta _<script></script>_.

## Importar plantilla

Para poder usar el header y el footer es necesario implementar _Layout_, una plantilla que ya contiene esos dos elementos. Se importa en la primera parte del archivo, mediante:

`import Layout from "@/layouts/Layout.astro";`

Esto solo lo importa, para que se vea hay que usarlo junto al _HTML_. Se coloca antes del _main_, como una etiqueta `<Layout></Layout>`

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/a430124f-9cb4-45e0-b432-be931127337b" />
</p>


</div>