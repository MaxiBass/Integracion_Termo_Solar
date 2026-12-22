# Termo Solar

Integración de Home Assistant que decide **cuándo calentar un termo
eléctrico** en una casa con placas solares, batería y tarifa con periodos
(Punta / Llano / Valle). Sustituye a un puñado de automatizaciones y
ayudantes por un solo dispositivo que, además, **explica cada decisión**.

La idea: que a la hora de la ducha haya agua caliente, gastando primero el
sol que sobra, después el Valle y nunca la Punta.

## Qué hace

Cada 30 segundos mira cómo está el agua y elige, por este orden:

1. **Sol.** Si a las placas les sobra potencia para el termo entero durante
   2 minutos, lo enciende. Lo apaga si el sol falta 3 minutos (una nube no
   lo apaga y lo enciende sin parar). Calienta hasta la *temperatura
   objetivo*; si además la batería está llena —ese sol se iba a exportar—,
   sigue hasta la *temperatura máxima con sol*.
   Si la previsión dice que hoy no va a sobrar sol y la batería está por
   debajo del 80 %, ese sol se deja para la batería, salvo que falte agua
   para la ducha.
2. **Valle.** Los días laborables, en las horas previas al fin del Valle,
   mira la previsión solar del día. Si **no va a sobrar sol** (previsión
   prudente − lo que gasta la casa de día − lo que le cabe a la batería <
   lo que pide el termo), calienta en Valle, **lo más tarde posible** para
   que el agua llegue caliente a la tarde. Si va a sobrar, espera al sol.
3. **Respaldo.** A la *hora del respaldo*, si a la *hora de la ducha* el
   agua no va a llegar a la *temperatura mínima*, calienta con lo que haya
   (red o batería) hasta el objetivo. **Nunca en Punta.** Cubre los días en
   que la previsión falló, los festivos sin sol y un gasto fuerte de agua a
   media tarde.

Y siempre:

- **No pasa de la potencia contratada**: si con el termo se va a pasar,
  espera; si ya está encendido y la casa sube, lo pausa y vuelve cuando cabe.
- **Sin sonda no calienta**: si deja de dar dato, apaga el termo en el acto.
  Si lo habías encendido a mano y la sonda vuelve en menos de una hora, lo
  retoma.
  Si lleva 20 minutos sin moverse con el termo encendido, la da por atascada y
  no vuelve a calentar hasta que marque otro valor, aunque se reconecte o se
  reinicie Home Assistant.
- **Sin red eléctrica** (corte de luz) no enciende.
- Un **encendido a mano** se respeta hasta la temperatura máxima, pero también
  se pausa si la casa pasa de la potencia contratada. Si vuelve a caber en
  menos de una hora, lo retoma; si no, lo olvida.
- Un **apagado a mano** no se respeta: con «Control» encendido, si toca
  calentar lo vuelve a encender. Para tenerlo apagado, apaga «Control».

## Simulación primero

Recién instalada **no toca el termo**: el interruptor «Control» está
apagado y la integración solo calcula. `binary_sensor.termo_solar_orden`
dice lo que mandaría y `sensor.termo_solar_motivo` por qué; compáralos unos
días con lo que hace tu sistema actual. Cuando te convenza, desactiva tus
automatizaciones del termo y enciende «Control».

## Entidades

| Entidad | Qué es |
|---|---|
| `sensor.termo_solar_estado` | Esperando / Calentando con sol / en Valle / respaldo / a mano / en pausa por potencia / sin datos / sonda atascada |
| `sensor.termo_solar_motivo` | La explicación, en una frase |
| `binary_sensor.termo_solar_orden` | Lo que manda (o mandaría) al termo |
| `sensor.termo_solar_energia_necesaria` | kWh que faltan hasta el objetivo |
| `sensor.termo_solar_temperatura_ducha` | Temperatura prevista a la hora de la ducha si no se calienta |
| `sensor.termo_solar_excedente` | W que sobran de las placas sin contar el termo |
| `sensor.termo_solar_sol_sobrante` | kWh de sol que van a sobrar hoy (negativo: no sobra); el desglose, en sus atributos |
| `sensor.termo_solar_energia_hoy` | kWh que ha gastado hoy el termo, y con qué fuente |
| `sensor.termo_solar_kwh_por_grado` | Aprendido de cada calentado |
| `sensor.termo_solar_consumo_casa` | Consumo de la casa de día, aprendido hora a hora |
| `switch.termo_solar_control` | Encendido: manda. Apagado: simula |
| `number.termo_solar_objetivo` | Temperatura objetivo (51 °C). Si en el alta indicas un ayudante, es el suyo: lo refleja y, si la cambias aquí, se escribe en él |
| `number.termo_solar_extra_sol` | Grados por encima del objetivo hasta los que calienta con sol sobrante (9 → 60 °C) |
| `number.termo_solar_margen_ducha` | Grados por debajo del objetivo que se admiten a la hora de la ducha (9 → 42 °C) |
| `number.termo_solar_potencia` | Potencia del termo (1700 W) |
| `number.termo_solar_margen_prevision` | Cuánto se le quita a la previsión solar (15 %) |
| `time.termo_solar_hora_ducha` | Hora de la ducha (19:00) |
| `time.termo_solar_hora_respaldo` | Hora del respaldo (16:00) |
| `time.termo_solar_fin_valle` | Fin del Valle en laborables (08:00) |

## Qué necesita

Obligatorio: el interruptor del termo, una sonda de temperatura del agua,
la potencia de las placas, el consumo de la casa y un sensor con el periodo
tarifario (`Punta` / `Llano` / `Valle` o `P1` / `P2` / `P3`).

Opcional: un ayudante (`input_number`) con la temperatura objetivo, si ya
la ajustas en uno según la época del año; un sensor de día laborable, la previsión de
[Solcast](https://github.com/BJReplay/ha-solcast-solar) («Pronóstico hoy»),
la carga de la batería y su capacidad, la potencia de la red con la
potencia contratada, y un sensor de «hay red».

Las otras dos temperaturas van **referidas al objetivo**: al bajarlo en
verano o subirlo en invierno, la máxima con sol y la mínima de la ducha se
mueven con él.

El termostato del propio termo tiene que estar **por encima** de la
temperatura máxima con sol (objetivo + grados extra): es el seguro si Home Assistant se para con el
termo encendido.

## Instalación

HACS → ⋮ → Repositorios personalizados → esta URL, categoría Integración.
Instalar, reiniciar Home Assistant y añadir «Termo Solar» en Ajustes →
Dispositivos y servicios.

El porqué de cada decisión está en [docs/DECISIONES.md](docs/DECISIONES.md).
