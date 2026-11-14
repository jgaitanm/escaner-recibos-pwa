# Escáner Móvil de Facturas Fiscales DGI (Panamá) - PWA

Aplicación Web Progresiva (PWA) 100% autónoma que digitaliza y procesa tickets térmicos y facturas físicas de comercios panameños (**Super Carnes, Super 99, Grupo Rey, Riba Smith, Farmacias Arrocha, PriceSmart, Mercaditos**).

## Características
- **OCR 100% en el Navegador:** Utiliza WebAssembly (`Tesseract.js`) con modelo en español sin necesidad de servidores backend.
- **Parser Fiscal Panameño:** Reconoce códigos de barra multilínea, cantidades, precios unitarios, ITBMS y totales fiscales.
- **Privacidad Total (Zero Knowledge):** No almacena tus datos en ningún servidor externo.
- **Sincronización Opcional:** Permite exportar a JSON, copiar a WhatsApp o hacer commit directo a un repositorio privado de GitHub mediante su API REST.

## Despliegue
Diseñado para ejecutarse directamente desde GitHub Pages:
[https://jgaitanm.github.io/escaner-recibos-pwa/](https://jgaitanm.github.io/escaner-recibos-pwa/)
