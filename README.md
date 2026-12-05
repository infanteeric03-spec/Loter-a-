# Mis décimos

Web app para guardar tus décimos y boletos de las loterías del Estado (Navidad, El Niño, Lotería Nacional, Primitiva, Bonoloto, Euromillones y El Gordo) y ver si han salido premiados.

- Acceso con correo y contraseña: cada persona ve solo sus boletos.
- Escáner: haz una foto al boleto y se añade solo.
- Comprobación automática cada noche tras los sorteos.

Web: https://infanteeric03-spec.github.io/Loter-a-/

Datos en Supabase (tablas `loteria_boletos` y `loteria_sorteos`, con RLS por usuario) y función `loteria-escanear` para leer las fotos.
