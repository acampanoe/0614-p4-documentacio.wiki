# Funcionament final de `compras.js`

El fitxer defineix tres classes i, al final, un petit exemple d'ús.

## Relació entre les classes

- Un `Usuario` té un `Carrito`.
- Un `Carrito` conté diversos `Producto`.
- Cada `Producto` sap calcular el seu import.

## Què fa l'exemple, pas a pas

1. Es creen dos productes: un portàtil (1.200 € × 1) i un ratolí (20 € × 2).
2. Es crea l'usuari `Juan`, amb el seu carret buit.
3. Juan afegeix els dos productes amb `agregarProductoAlCarrito()`.
4. `finalizarCompra()` calcula el total (1.200 + 40 = 1.240 €), el mostra per consola i buida el carret.

## Sortida

```
Usuario Juan ha realizado una compra por un total de 1240€
```

## Com executar-lo

```bash
node compras.js
```

[Tornar a l'inici](Home)
