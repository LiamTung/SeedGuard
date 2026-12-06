# Placa QR de frase semilla
Placa de acero inoxidable 316L de 5 mm de grosor para almacenar el código QR de tu frase semilla, diseñada para usarse con Seed Signer.

## Instrucciones
1. Limpia toda la superficie con alcohol isopropílico.
2. Rellena los módulos correspondientes del **código QR estándar 29×29** exportado desde Seed Signer con un rotulador de pintura negro.
3. Escanea el código y confirma que Seed Signer lo importa correctamente.
4. Una vez comprobado, usa un punzón para hacer hendiduras en cada módulo del QR.
5. Rellena de nuevo las hendiduras con el rotulador de pintura negro.

> Importante: Verifica siempre que se pueda escanear antes del marcado permanente. El punzonado puede deformar el patrón y hacer que el QR no se lea.

## Archivos del proyecto
- `Core.DXF`: Archivo del contorno de la placa

## Material y proceso
Dimensiones: 85 × 85 × 5 mm, acero inoxidable 316L cepillado.

Por qué 316L en lugar de titanio TC4:
Aunque el TC4 tiene un punto de fusión más alto, empieza a formar capas de óxido alrededor de los 400 °C. En incendios domésticos extremos cercanos a los 700 °C, pueden aparecer capas de óxido porosas y frágiles que destruyen el patrón superficial.
El 316L se comporta mucho mejor en este escenario. Su temperatura solidus ronda los 1371 °C, prácticamente inalcanzable en un incendio doméstico habitual, por lo que la placa base no se funde.

Marcado recomendado: Láser de fibra MOPA, en foco para marcado negro. Mantén el grabado poco profundo para evitar capas de refusión que dificulten el escaneo.

## Ventajas
1. Excelente resistencia a la corrosión, difícil de oxidar en condiciones normales.
2. Alto punto de fusión; un incendio súbito en una vivienda normalmente no funde el material.
3. Mejor conservación del patrón ante el calor que el titanio TC4.
4. Peso controlado.
5. Compatible con Coldcard Q, Blockstream Jade, Foundation Passport, Onekey Pro 2, Krux y Specter DIY.

## Advertencias
- Esta placa guarda el código QR de la frase semilla en texto plano. **No lo manejes ni lo muestres nunca cerca de dispositivos conectados a Internet.**
- Guárdalo separado de tu Seed Signer, preferiblemente en una ubicación distinta.
- No es indestructible: puntos calientes locales, calor continuo, humo y exposición química pueden hacer que el QR deje de leerse. La pintura es orgánica y se carboniza con el fuego.
- Mantén varias copias de seguridad sin conexión; no confíes únicamente en esta placa.
