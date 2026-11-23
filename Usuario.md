# Classe `Usuario`

Una persona que fa compres. Cada usuari té el seu propi `Carrito`.

## Constructor

```js
new Usuario(nombre, correo)
```

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `nombre` | `string` | Nom de l'usuari |
| `correo` | `string` | Correu electrònic |

## Propietats

- `nombre`: nom de l'usuari.
- `correo`: correu electrònic.
- `carrito`: instància de `Carrito`, creada buida amb l'usuari.

## Mètodes

### `agregarProductoAlCarrito(producto)`

Delega a `carrito.agregarProducto(producto)`. No retorna res.

### `finalizarCompra()`

Calcula el total del carret, el mostra per consola i buida el carret.

```js
const usuari = new Usuario("Juan", "juan@example.com");
usuari.agregarProductoAlCarrito(new Producto("Mouse", 20, 2));
usuari.finalizarCompra(); // Usuario Juan ha realizado una compra por un total de 40€
```

[Tornar a l'inici](Home)
