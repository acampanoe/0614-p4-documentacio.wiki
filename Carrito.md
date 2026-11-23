# Classe `Carrito`

Llista dels productes que un usuari vol comprar.

## Constructor

```js
new Carrito()
```

Crea un carret buit.

## Propietats

- `productos`: array de `Producto` amb el contingut del carret.

## Mètodes

### `agregarProducto(producto)`

Afegeix un `Producto` al final del carret. No retorna res.

### `calcularTotalCarrito()`

Suma `calcularTotal()` de cada producte amb `reduce` i retorna el total en euros (0 si el carret és buit).

### `vaciarCarrito()`

Treu tots els productes del carret. No retorna res.

```js
const carrito = new Carrito();
carrito.agregarProducto(new Producto("Mouse", 20, 2));
carrito.calcularTotalCarrito(); // 40
```

[Tornar a l'inici](Home)
