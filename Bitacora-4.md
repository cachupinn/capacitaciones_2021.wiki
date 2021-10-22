La capacitación de esta semana consistió en visión 3D, y el desafío semanal trata de implementar un detector de patitos que calcule la visión 3D.

%¿Cómo enfrentaste el desafío?
Para lograr este desafío, se dieron las funciones _mov_duckiebot(key)_ que define el moviemiento del duckiebot, _draw_dets(obs, dets)_ la cual dibuja el contorno del blob, y _red_alert(obs)_ que muestra una pantalla roja. También se tuvo que construir la función _det_duckie(obs)_ la cual entrega la detección del patito (contorno), esta se realizó con código del desafío anterior.

Utilizando lo anteriormente mencionado, se calculó la distancia real, la aproximada, y el tamaño en pixeles del patito. Además, cuando el duckiebot se encuentra muy cerca del patito, se emite una alerta en forma de una pantalla roja, evitando que el duckiebot siga avanzando para no atropellar al patito. 

Los conceptos vistos en clases fueron de mucha ayuda para realizar el desafío, ya que así se puede entender mejor como trabajar con las distancias y como calcularlas.

Lo más complejo del desafío fue calcular la constante "C", pues no entendía bien de donde salía y como se calculaba. Además, me costo lograr que el duckiebot dejara de avanzar cuando este estuviera muy cerca del patito sin que el programa se cerrara, ya que no sabía bien como ingresar al diccionario. Sin embargo, logré entender como calcular "C" y pude acceder al diccionario para que el duckiebot dejara de avanzar cuando estuviera muy cerca del patito. 

Finalmente, gracias a este desafío pude aprender a trabajar con distancias en el simulador y a como crear alertas.