- ### BindED no carga los binds que tengo configurados en el juego:
     - **Solución 1**: Mira que los binds sean de teclado. BindED no recoge ningún botón de mouse ni mando o Joystick.
     - **Solución 2**: Si los binds son de teclado y sigue sin funcionar, mira de abrir VoiceAttack como administrador.


- ### Tengo la versión Steam de VoiceAttack, pero no se configura:
     - **Causa**: Por un error que estoy intentando averiguar, el encapsulador 7zip no deja que saque listas de software x86.
     - **Solución**: 

1.       Descargas la versión 80beta1: https://1drv.ms/u/s!AtU0ym2slNFVhNwdZ3NgbmwVz0EY8Q

2.       Crea una carpeta y pon el hoksipack 3.1.0-80beta1.exe allí.

3.       Descárgate e instala el 7-zip (https://www.7-zip.org/download.html)

4.       Una vez instalado 7-zip, haz clic derecho en el Hoksipack y busca el menú de 7zip "Extraer aquí"

5.       Ejecuta COMO ADMINISTRADOR el script "install_pack.cmd"

5.       Aunque le digas no a todo, hay un momento que te detectará la instalación en Steam, le dices que si quieres configurarla y voilà!

- ### Lo he probado todo y aún así VoiceAttack no se me configura solo.
     - Causa: Quizás hayas tenido antes la versión de VA standalone y ahora tienes la Steam o viceversa
     - Solución: Limpiar todo rastro de VoiceAttack en tu ordenador
          1. Desinstala VoiceAttack, EDDI y G19s
          2. Eliminar carpeta %localappdata%\Voiceattack.com
          3. Eliminar carpeta %appdata%\Voiceattack (ojo si tenías configuraciones guardadas, copialas antes en otro sitio)
          4. Vuelve a ejecutar HoksiPack diciendole que Si a todas las opciones.