# Spec: Operación Amigo Invisible

Diagrama editable del flujo actual. Si cambia el comportamiento, actualizamos este diagrama junto con la página.

```mermaid
sequenceDiagram
    actor Juli
    participant UI as Página
    participant Juego
    participant Audio

    UI->>Juli: Bienvenida con Termi contento fijo
    Juli->>UI: Toca Empezar
    UI->>Audio: Inicia música relajante
    UI-->>Juli: Muestra aviso para subir el volumen
    Juli->>UI: Confirma OK

    loop Rondas 1 y 2
        UI->>Juli: Muestra 3 o 4 dígitos, uno por segundo; Termi contento
        UI-->>Juli: Pide repetir la secuencia; Termi pensativo
        Juli->>UI: Ingresa los dígitos, juntos o con separadores
        UI->>Juego: Compara la respuesta
        alt Respuesta correcta
            Juego-->>UI: Habilita la siguiente ronda
        else Respuesta incorrecta
            Juego-->>UI: Pide intentar otra vez
        end
    end

    UI->>Juli: Muestra los primeros 6 dígitos de la ronda 3 a 1 segundo
    UI->>Audio: Cambia música relajante por metal
    UI-->>Juli: Termi se pone rojo y la secuencia pasa a 150 ms
    UI->>Juli: Termina la secuencia y pide una respuesta; Termi pensativo
    Juli->>UI: Ingresa los dígitos
    UI-->>Juli: Muestra a Termi malvado diciendo "Era un chiste, jaja."
    UI-->>Juli: Después del diálogo, muestra el cartel con la pista de Quilmes
    Juli->>UI: Toca Pasar al siguiente nivel
    UI-->>Juli: Abre el juego de topos en una grilla 4×4
    Juli->>UI: Toca Empezar nivel 2
    loop Hasta atrapar 5 topos
        UI-->>Juli: Muestra un topo en una casilla aleatoria
        Note over UI,Juli: Visible y luego oculto por igual: 1 s, 0,75 s, 0,5 s, 0,40 s, 0,25 s
        alt Juli toca el topo a tiempo
            UI-->>Juli: Suma 1 al contador; espera el mismo intervalo y muestra otro topo
        else Se acaba el tiempo
            UI-->>Juli: No suma; espera el mismo intervalo y vuelve a intentar
        end
    end
    UI-->>Juli: Dice "Wow qué habilidad"
    UI-->>Juli: Después del mensaje, muestra la pista 2: su amigo invisible es hombre
    Juli->>UI: Toca Pasar al siguiente nivel
    UI-->>Juli: Abre la pantalla de Ingenio
    loop Hasta 6 intentos
        Juli->>UI: Envía una palabra de 5 letras
        UI-->>Juli: Colorea letras: azul correcta, amarillo presente, gris ausente
        alt Palabra correcta
            UI-->>Juli: Cartel contento: "FELICITACIONES! Sí, era yo. Podés abrir el regalo"
            Juli->>UI: Toca Aceptar
            UI-->>Juli: Vuelve a la bienvenida
        else Sexto intento incorrecto
            UI-->>Juli: Termi pensativo: "¡Intentá mejor la próxima vez! Te quedaste sin regalo."
            Juli->>UI: Toca Aceptar
            UI-->>Juli: Vuelve a la bienvenida
        else Quedan intentos
            UI-->>Juli: Pide otro intento
        end
    end
```

## Personaje

Las expresiones se cargan desde `img/termi/alpha/`, donde se convirtieron los rellenos blancos a transparencia. Los originales se conservan en `img/termi/`.

- Bienvenida y reproducción de números: `contento.png`
- Espera de respuesta en todas las rondas: `pensativo.png`
- Tramo rápido: `enojadorojo.png`
- Después de responder la ronda 3: `malvado.png`, seguido por el cartel de pista
- Otras expresiones disponibles: `desafiante.png`, `enojado.png`, `malvado.png`

## Música

La pista relajante comienza al tocar **Empezar**. Al comenzar el tramo de 150 ms, entra el riff metal; al terminar, vuelve la pista relajante. La página no muestra un indicador de música.

## Nivel 2: Habilidad

La grilla tiene 4×4 casillas y solo muestra un topo a la vez. Cada aparición elige una casilla aleatoria. Los cinco primeros aciertos avanzan por los intervalos de 1 s, 0,75 s, 0,5 s, 0,40 s y 0,25 s. El topo permanece visible por ese intervalo y, al ocultarse, el siguiente intento comienza tras una pausa igual. Un topo que se escapa no suma al contador y repite el mismo intervalo.

Al llegar a 5/5 se muestra **“Wow qué habilidad”**. Después se revela la pista **“Tu amigo invisible es hombre.”**

## Nivel 3: Ingenio

Es un Wordle de seis intentos para una palabra de cinco letras. La solución es **LUKAS**. Azul significa letra correcta en su lugar; amarillo, letra presente en otra posición; gris, letra ausente. Si acierta, el robot contento lo felicita y le permite abrir el regalo. Si agota los intentos, Termi pensativo le dice que se quedó sin regalo; **Aceptar** vuelve a la bienvenida.
