# Youtube plugin para TinyMCE Versión 4.

### Atención 
El plugin utiliza las clases de bootstrap 4 para crear los div responsives. 

### Instalar el plugin
1. Al descargar el plugin se deberá renombre la carpeta del proyecto "tinypluginyoutube" por youtube.
2. Copiar la carpeta dentro de tinymce/plugins

### Ejemplo de uso
`tinymce.init({ 
            selector: '#descr',
            inline: true,
            menubar: false,
            plugins : 'hr link image advlist stylebuttons table youtube',
            toolbar: ['undo redo  | bold italic underline | style-p style-h2 btnformat | btnalign bullist table | link image youtube'],
});`
