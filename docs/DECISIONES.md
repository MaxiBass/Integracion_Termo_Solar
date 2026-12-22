# Decisiones de diseño

## 1. Para qué

En casa del autor el termo lo llevaban ocho automatizaciones, cuatro
ayudantes y tres plantillas. Funcionaba, pero una de las piezas (la que
calentaba en Valle si no iba a haber sol) estuvo meses sin actuar por una
mezcla de unidades y nadie lo notó: no hay una entidad que diga «hoy he
decidido esto por esto».

Esta integración es lo mismo en una sola pieza, con pruebas y con la
explicación a la vista. **No busca ahorrar más**: medido con un mes de
datos reales, entre la mejor y la peor forma de calentar el termo hay pocos
euros al mes. Busca que haya agua caliente siempre y que, si algo falla, se
vea.

Queda fuera, a propósito, decidir la carga de la batería desde la red: con
los programas horarios del inversor ya casi no se importa fuera del Valle.

## 2. Tres fuentes, en este orden

**Sol → Valle → respaldo de la tarde.** Y no hay «una vez al día»: cada
decisión mira la temperatura del agua. Si a media tarde alguien gasta el
depósito, el respaldo lo ve y recalienta; con un contador de «ya he
calentado hoy», no.

El respaldo no elige fuente: enciende, y el inversor dará red o batería
según sus programas. Lo único que la integración se niega a hacer es
empezar o seguir en **Punta**.

Los festivos (día no laborable) no se calienta de madrugada: todo el día
es Valle, así que se espera al sol y, si no llega, el respaldo completa por
la tarde al mismo precio y sabiendo ya lo que ha pasado.

## 3. Umbrales

| Qué | Valor | Por qué |
|---|---|---|
| Excedente para encender | la potencia del termo, 2 min | que el termo entero salga del sol |
| Excedente para apagar | potencia − 300 W, 3 min | las nubes pasan; 300 W de la batería se toleran |
| Mínimo encendido / apagado con sol | 5 min | el relé y el termo no son un intermitente |
| Histéresis | 3 °C | no recalentar por un grado |
| Batería «llena» | 97 % | a partir de ahí el excedente se exporta |
| ICP | > 1,1 × contratada 10 min, o > 1,5 × al instante; vuelve tras 2 min cabiendo | igual que la automatización anterior, que estaba decidida así |
| ICP y batería | lo que la batería carga desde la red no cuenta para decidir si el termo cabe | el inversor limita la importación: con el termo encendido carga menos. Sin esto, una noche de carga desde la red dejaba el termo 2 h en pausa. Con el termo ya encendido se vigila la red real, por si el inversor no ajusta |
| Tras un reinicio | el excedente se vuelve a confirmar 2 min; con batería y sin dato de su carga, el sol no se usa (salvo agua por debajo de la mínima) | el 04/12 encendió a los 20 s de un reinicio con lo que recordaba de antes y sin saber que la batería estaba a medias |
| Sonda atascada | 20 min encendido sin que cambie el VALOR | hasta la v0.1.5 era 1 h, como la automatización antigua; Maxi lo bajó el 07/12 (con el termo encendido la sonda sube ~0,3 °C/min, y una hora a ciegas son ~19 °C). Una caída a «no disponible» y vuelta con el mismo valor no es un cambio, y el último valor con su hora se guarda en disco: el 07/12 la sonda se quedó en 27,6 °C y, al reconectarse y tras un reinicio, la cuenta se ponía a cero y calentó otra hora a ciegas |
| Sonda atascada, después | sigue así (también sin dato y tras reiniciar) hasta que la sonda marque otro valor | que vuelva con el valor congelado no prueba nada |
| Sonda sin dato | el termo se apaga en el acto | hasta la v0.1.4 se seguía 5 min con el último valor; con una sonda que no se sabe si mide, no se calienta |
| Ventana del Valle | 4 h antes de su fin | decidir con la previsión más reciente |
| Colchón del Valle | 10 % del tiempo + 30 min | las pausas del ICP al final del Valle no se recuperan (se vio: 18 min de pausas y el agua 4 °C corta) |
| Sol en día sin sobrante | batería ≥ 80 % | ver §4 |
| Pérdidas | 1,8 % por hora de (T − 22 °C) | medido: 0,5 °C/h a 50 °C |

El excedente se calcula como placas − (consumo − termo si está encendido):
así el propio termo no se cuenta como consumo de la casa y el umbral de
encender y el de apagar son comparables.

## 4. ¿Va a sobrar sol hoy?

En invierno casi ningún día se exporta: cada kWh de sol que se lleva el
termo deja de ir a la batería, y esa energía se acaba comprando más cara.
Por eso «hay sol» no basta; tiene que **sobrar**:

    sol previsto × (1 − margen)
      − consumo de la casa en las horas de sol
      − lo que le cabe a la batería
      − lo que pide el termo            ≥ 0

y además tiene que haber **potencia**: medias horas, antes de la hora del
respaldo, en las que el sol previsto menos la casa cubra el termo entero,
suficientes para calentarlo. Si falla cualquiera de las dos, Valle. Sin
previsión, también Valle.

Contrastado con 31 días reales (octubre–noviembre): acierta 23 de los 24
días en que la respuesta estaba clara, y el fallo es de los baratos (dijo
«Valle» un día que sobró: unos céntimos). La regla anterior, con un margen
fijo en vez del consumo real, acertaba 21 y sus 3 fallos eran de los caros
(dijo «sol» y no sobró).

La misma cuenta se repite durante el día, con el sol que queda y el hueco
que le queda a la batería. Si sale negativa y la batería está por debajo
del 80 %, el modo sol no enciende aunque en ese momento sobre potencia:
ese sol es de la batería. Dos excepciones: si el agua no va a llegar a la
mínima de la ducha, se calienta (el agua va primero), y sin previsión no se
le niega el sol al termo. A partir del 80 % se da por hecho que la
previsión se quedó corta.

El margen del 15 % sale de ahí: la previsión se pasa más veces de las que
se queda corta, sobre todo los días malos.

## 5. Lo que aprende

- **kWh por grado**: de cada calentado real de al menos 30 min y 10 °C
  (potencia × tiempo ÷ grados), con media móvil (peso 0,2) y solo si sale
  entre 0,06 y 0,12. Empieza en 0,09 (≈ un termo de 80 L). En calentados
  cortos la sonda se calienta antes que el depósito y el valor sale bajo
  (se vio 0,047 con 18 min): por eso no cuentan.
- **Consumo de la casa sin el termo**, media de cada hora, laborables
  aparte de festivos, con la misma media móvil. Donde aún no ha aprendido,
  400 W.

Se escribe en disco cada ~2 min (desde la v0.1.7; antes, por un fallo, solo
al parar HA de forma limpia, y un corte de luz se lo llevaba todo).

Las dos cosas se aprenden también en simulación, mirando el interruptor
real. Se guardan en `.storage/termo_solar` junto con la memoria de la
decisión, así que un reinicio a mitad de un calentado no lo corta: al
arrancar, la sonda tarda unos segundos en dar valor y esos «sin datos»
paran el termo pero no borran el modo en curso.

## 6. Simulación y control

«Control» apagado (por defecto): no se manda nada. La decisión se calcula
igual; solo cambia que no hay modo «manual» (el termo lo llevan otros).

«Control» encendido: la integración pone el interruptor como diga la
decisión y lo repite si no coincide (un relé Zigbee que vuelve de «no
disponible» encendido se apaga). Excepción: si alguien lo enciende a mano
—un paso de apagado a encendido que la integración no ha pedido—, se
respeta hasta la temperatura máxima. Si la sonda deja de dar dato se apaga
igual, pero desde la v0.1.9 se retoma si vuelve en menos de una hora
(`MANUAL_ESPERA`, como con la potencia contratada): un parpadeo de la sonda
lo cancelaba.

Un apagado a mano no se respeta: si toca calentar, lo vuelve a encender. Es a
propósito (nadie se queda sin agua por un toque), y para tenerlo apagado está
«Control».

Al apagar «Control» se apaga el termo si lo había encendido la integración:
nadie más lo iba a apagar.

## 7. Una sola temperatura que tocar

El autor ajusta a mano la temperatura del agua según la época del año, en
un ayudante que ya usaban sus automatizaciones. Por eso:

- Si en el alta se indica ese **ayudante**, el objetivo es el suyo. No hay
  dos sitios donde cambiarlo: `number.termo_solar_objetivo` lo refleja (con
  sus límites) y, si se cambia ahí, se escribe en el ayudante. Si el
  ayudante deja de estar disponible, se sigue con su último valor.
- La temperatura máxima con sol y la mínima de la ducha no son valores
  fijos sino **grados respecto al objetivo** (+9 y −9 por defecto). Con
  valores fijos, al bajar el objetivo en verano la mínima de la ducha
  quedaría por encima de él y el respaldo saltaría todas las tardes.

## 8. Entidades

`entity_id` fijos (`sensor.termo_solar_estado`…), para que paneles e
historial no dependan de cómo se llame el dispositivo. Los ajustes del día
a día son entidades (`number`, `time`, `switch`) y se guardan en las
opciones de la entrada sin recargar; las entidades de origen se cambian en
Configurar.

## 9. Pendiente

- Aprender también la potencia del termo y las pérdidas.
- Avisar (notificación) cuando el respaldo no llega a tiempo o la sonda se
  atasca; hoy solo se ve en el estado.
