# Captura de firma con Sign Plus

Este ejemplo muestra cómo capturar una firma manuscrita en una página web. En [index.html](./index.html), la página carga la biblioteca local `sign_plus.min.js` y monta el componente `SignPlus` en el contenedor `#firma`.

## Probar el ejemplo

1. Abre `index.html` en el navegador con `sign_plus.min.js` en el mismo directorio.
2. Dibuja un trazo de prueba. Al terminar, `onEndSignature` recibe la imagen y el ejemplo la imprime en la consola del navegador.
3. Pulsa **Borrar** para limpiar el área de captura y repetir la prueba.

Usa trazos ficticios y evita registrar firmas reales en la consola.

## Del trazo al documento firmado

La [firma autógrafa digital](https://www.sumamexico.com/firma-autografa-digital) permite capturar el trazo en pantalla. Para integrar la verificación de identidad y asociar la evidencia al documento, consulta el flujo de [firma electrónica de SUMA México](https://www.sumamexico.com/firma-electronica).
