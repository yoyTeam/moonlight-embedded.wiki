Welcome to the moonlight-embedded wiki!

Este proyecto es un clon de moonlight-embedded para el cliente de Binoculares militares.
Se realizó este fork por la problemática de transmitir en tiempo real desde un Desktop al binocular donde había una Raspberry PI, para ello se probaron una gran variedad de software que realizaban streaming, pero este tiene la particularidad de utilizar las apis de Nvidia para la transmisión de audios y video.
El Hack que se aplicó es poner un layer con efectos sobre el decode x264 para ello se utilizó a Api EGL Render la cual permite crear dos buffers donde una es el video y otra es OpenGL con ciertos shaders de efectos.

para más información [leer aquí](https://books.google.cl/books?id=I8rBDQAAQBAJ&pg=PA181&lpg=PA181&dq=raspberry+pi+omx+egl+render&source=bl&ots=3TUj1oFojJ&sig=MCWtLmBNJ9Qn_rNoF4DRLSi1His&hl=en&sa=X&ved=0ahUKEwi02vWb_uPYAhVDH5AKHZJED34Q6AEIOjAC#v=onepage&q=raspberry%20pi%20omx%20egl%20render&f=false)
