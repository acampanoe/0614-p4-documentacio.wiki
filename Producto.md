# Classe `Producto`

Representa un article de la botiga, amb el seu preu i la quantitat que es vol comprar.

## Constructor

```js
new Producto(nombre, precio, cantidad)
```

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `nombre` | `string` | Nom del producte |
| `precio` | `number` | Preu d'una unitat, en euros |
| `cantidad` | `number` | Unitats que es volen comprar |

## Propietats

- `nombre`: nom del producte.
- `precio`: preu d'una unitat.
- `cantidad`: nombre d'unitats.

## Mètodes

### `calcularTotal()`

Retorna `precio * cantidad`, és a dir l'import total d'aquest producte.

```js
const portatil = new Producto("Laptop", 1200, 1);
portatil.calcularTotal(); // 1200
```

[Tornar a l'inici](Home)
