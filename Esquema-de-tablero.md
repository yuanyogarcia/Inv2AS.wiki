# Esquema de Tablero

![aaaaa](https://lh3.googleusercontent.com/w8z8JrR2g17MTuf8J8EclQOahjkgfKPJw3E8dsAHWLZnRmuW6qbMtY0qUx28uLOHTXqsxw5Qbod7MKYpgDUNLx_1d47iCuuBROHMvVBS9T-f0wH7lGO3TNjxePoJHTT6TNPtnHY3TPr-beseVK8SEpyyZB0tuVhKVb1Q8oAiiNor1W2YsVzYQsY1sgVKBpN6MRiVw0x6VMQrcZt-TPt7lK4m8HpQ5_kWheOeJhxqI7Zrwh75yzjn2YiV4GN7Wsbllz7B6rr-DN-YfSYN2NMBITodQP0FA2-SN3EK1XAwA1IW95B8GvSBJcNQlgKLxaJIv_UykXb6l7sMyChkYMgyBp7qfD_SUmkwtQ-aYcSeFeSJ-kCFwC7VAavj2roGO7QyLBduGfaAc7fNM9ZQR_O3tis1yrFvDyapJpCta9FGNFDHyxUPIWXTx_sSw_0gazPUeHcHsXODZPGhGL0dyffI-igu-kIMNniKqqvkl5_Web_5gl2hEreIhGIz3K3Xv7Z6T3nK50ss1WP7s5QfpjJ9f7IargruhQhcz4vGglGhMRgvXxrEJBkNxmX3cZgJJNoNJ1sBxUEZkolXUtE_UwH2SAHiaylkLdtIYjT6UCs=w1274-h959)

El Esquema de Tablero es una pieza elemental en la implementación del juego de Monopoly para Inv2AS puesto que es utilizado como guía a la hora de instanciar la clase Monopoly. El fichero casillas.txt contiene el Esquema, que a su vez se compone de los siguientes tipos de casilla y sus atributos:

# Salida (s)
- Nombre

# Calle (c)
- Nombre
- Precio
- Coste de construcción
- Alquiler
- Alquiler de una casa

_Ejemplo:_
_Nombre: Calle de Rosellón_
_Precio: 60 Euros_
_Coste de construcción: 50_
_Alquiler: 4_
_Alquiler de una casa: 20_

# Estación de Tren (e)
- Nombre
- Precio
- Alquiler

_Ejemplo:_
_Nombre: Estación Ferrocarriles Catalanes_
_Precio: 200 Euros_
_Alquiler: 50 Euros_

# Empresa de Servicios (u)
- Nombre
- Precio
- Alquiler

_Ejemplo:_
_Nombre: Endesa_
_Precio: 150 Euros_
_Alquiler: 4 Euros_

# Parking Gratuito (f)
- Nombre

# A la cárcel! (w)
- Nombre
