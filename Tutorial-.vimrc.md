# == VIM
* (en el putty hay que poner en keyboard en Xterm R6)
# == Eliminar espacios en banco / Remove whitespaces
* :%s/\s\+//g
# === Como eliminar todos los retornos de carro en vim.

:%s/\r//g

# == Borrar caracter '^M'

:%s/\r//g

Otra forma: <Esc>:%s/<Ctrl-V><Ctrl-M>//g

# === Insertar Comentarios

Primero debemos seleccionar las líneas que queremos comentar:/
1.- Presionamos CTRL-v para ponernos en modo visual de bloques./
2.- Nos movemos para seleccionar el conjunto de líneas a comentar./
3.- Una vez tenemos las líneas seleccionadas presionamos I (i mayúscula), luego el caracter a añadir (normalmente será la almohadilla). En cuanto presionemos ESC (2 veces) el caracter a añadir se insertará al principio de cada línea de las que hemos seleccionado./


Vim - Cambiar tabs por espacios y visceversa
Se pueden convertir los TAB a ESPACIOS

[[
:set et
:ret!
]]
Y también convertir los ESPACIOS  a TABS

[[
:set et!
:ret!
]]
# == Edicion - Hacer y deshacer 
* Pulsar ESC y r >> deshacemos
* CTRL + r >> Rehacemos