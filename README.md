# ¿Cuánta plata se te enfría?

Calculadora para inmobiliarias, hecha para que la entienda cualquier persona, aunque no use tecnología.

**Pruébala:** https://jfedrmon-spec.github.io/calculadora-automatizacion

## Qué hace

1. **Tus números:** metes, de un mes normal, tus consultas, cuántas respondes tarde, cuántos negocios cierras y cuánta plata te dejan. Ves cuánta plata se te enfría cada mes por no responder a tiempo.
2. **¿Vale la pena?:** pones lo que cuesta la automatización y ves en cuántos meses la recuperas, antes de decidir.
3. **Mes a mes:** cada fin de mes anotas los negocios que cerraste gracias a responder a tiempo y ves cuánto te ha devuelto la inversión.

Los datos quedan guardados en el navegador de quien la usa. No se envían a ningún lado.

## Cómo se calcula

- Consultas que se enfrían = consultas del mes × (respondidas tarde ÷ 10)
- Ganancia promedio por negocio = plata del mes ÷ negocios del mes
- Negocios perdidos = consultas que se enfrían × (negocios del mes ÷ consultas del mes)
- Plata que se enfría = negocios perdidos × ganancia promedio por negocio
- Retorno = lo que has ganado gracias a la automatización ÷ (pago inicial + mensualidades pagadas)

## Personalizar

Al final de `index.html`, en `CONFIG`:

- `WHATSAPP`: tu número con indicativo, sin + ni espacios (ej: `573001234567`). El botón final abre WhatsApp con el resultado de la persona ya escrito.

Los valores de ejemplo (120 consultas, 3 negocios que dejan $7.500.000 al mes, pago inicial de $1.500.000 y mensualidad de $350.000) están en `EJEMPLO`.
