# Amigo Secreto 🎁

Página estática para sortear un amigo secreto sin correos y sin que el organizador conozca las asignaciones.

## Cómo funciona

1. El organizador abre la página y pulsa **Realizar sorteo**.
2. El navegador genera una asignación aleatoria en la que nadie se saca a sí mismo y crea un **link personal cifrado** (AES-GCM) para cada participante. La asignación completa no se muestra ni se guarda.
3. El organizador envía a cada persona su link (botón de WhatsApp o copiar).
4. Cada persona abre su link, que la saluda por su nombre, y pulsa **Ver a quién me tocó**. Un link solo puede revelar el resultado de su dueño.

Cada sorteo tiene un código (ej. `K7QM2`) visible en todos los links para confirmar que todos pertenecen al mismo sorteo.

## Limitaciones

- No hay servidor: quien tenga un link puede ver ese resultado. Por eso el organizador no debe abrir links ajenos.
- "Hacer un sorteo nuevo" invalida el anterior en la práctica: hay que reenviar todos los links.
