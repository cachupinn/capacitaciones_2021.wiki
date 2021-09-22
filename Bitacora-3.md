Para el desafío semanal se realizó una actividad para introducir a la visión computacional que consistió en implementar un sistema de segmentación por color. 

En el archivo $det\_patos.py$ obtenido del repositorio de Duckietown en GitHub, se trabajó con la librería _OpenCV_ de Python. Primero se realizó un filtrado por colores amarillos, definiendo 

    `lower_yellow = np.array([255, 100, 0])`

    `upper_yellow = np.array([255, 255, 70])`

    `min_area = 2500`


Luego, se trasformó de espacio a HSV y se definió una máscara para filtrar los colores definidos anteriormente, para después definir las operaciones morfológicas de tipo _erosión_ y _dilatación_ como

`    mask_out = cv2.erode(mask, kernel, iterations = 1)`
    `mask_out = cv2.dilate(mask, kernel, iterations = 1)`

Luego, se definió el blob como


    `contours, hierarchy = cv2.findContours(mask, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)`

    `# Iterar sobre contornos y dibujar bounding box de los patos`
    `for cnt in contours:`
        `# Obtener rectangulo que bordea un contorno`
        `x,y,w,h = cv2.boundingRect(cnt)`
        `#Filtrar por area minima`
        `AREA = 1000000 `
        `if AREA > min_area: # DEFINIR AREA`
            `#Dibujar rectangulo en el frame original`
            `cv2.rectangle(img_out, (x,y), (x + w, y + h), (145,0,200), 2)`


Finalmente, se muestra en una ventana llamada "patos" la observación del simulador, y también se muestra en una ventana llamada "filtrado" la imagen filtrada, como se muestra a continuación

    `# Con los bounding boxes dibujados`
    `cv2.imshow('patos', cv2.cvtColor(obs, cv2.COLOR_RGB2BGR))`
    `cv2.imshow('filtrado', cv2.cvtColor(img_out, cv2.COLOR_BGR2RGB))`

Para mi fueron muy útiles los conceptos vistos en clases ya que no conocía nada sobre _OpenCV_, por lo que sin la clase no hubiese podido realizar el desafío semanal.

Lo más complejo del desafío fue encontrar el rango de colores adecuado para filtrar el amarillo. Para poder encontrar el rango adecuado utilicé el archivo _TutotialCV.ipynb_ facilitado por el equipo de Duckietown, siendome de mucha ayuda para realizar la actividad.

Gracias al desafío semanal pude conocer _OpenCV_ y también como funcionan los filtrados de imagen, los espacios de color, que son las operaciones morfológicas y que son y como se hacen los _Blobs_.