# ¿Cuánta plata se te enfría?

Calculadora para inmobiliarias, hecha para que la entienda cualquier persona, aunque no use tecnología.

**Pruébala:** https://jfedrmon-spec.github.io/calculadora-automatizacion

## Qué hace

1. **Tus números:** metes tus consultas del mes, cuántas respondes tarde y el valor de un arriendo o una venta. Ves cuánta plata se te enfría cada mes por no responder a tiempo.
2. **¿Vale la pena?:** pones lo que cuesta la automatización y ves en cuántos meses la recuperas, antes de decidir.
3. **Mes a mes:** cada fin de mes anotas los negocios que cerraste gracias a responder a tiempo y ves cuánto te ha devuelto la inversión.

Los datos quedan guardados en el navegador de quien la usa. No se envían a ningún lado.

## Cómo se calcula

- Consultas que se enfrían = consultas del mes × (respondidas tarde ÷ 10)
- Negocios perdidos = consultas que se enfrían × (cierres de cada 100 ÷ 100)
- Plata que se enfría = negocios perdidos × lo que ganas por negocio
- Comisión sugerida: un mes de arriendo, o el 3 % del valor en una venta (se puede cambiar)
- Retorno = lo que has ganado gracias a la automatización ÷ (pago inicial + mensualidades pagadas)

## Personalizar

Al final de `index.html`, en `CONFIG`:

- `WHATSAPP`: tu número con indicativo, sin + ni espacios (ej: `573001234567`). El botón final abre WhatsApp con el resultado de la persona ya escrito.

Los valores de ejemplo (120 consultas, arriendo de $2.500.000, pago inicial de $1.500.000 y mensualidad de $350.000) están en `EJEMPLO`.
