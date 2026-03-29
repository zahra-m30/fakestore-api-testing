FakeStore API Testing — DummyJSON

Proyecto de pruebas funcionales de API REST utilizando Postman
y la API pública DummyJSON.

Tecnologías utilizadas
- Postman
- DummyJSON API (https://dummyjson.com)

Endpoints testeados

| Request             | Método | Status esperado | Resultado |
|---------------------|--------|-----------------|-----------|
| GET All Products    | GET    | 200             | ✅ OK     |
| GET Product by ID   | GET    | 200             | ✅ OK     |
| POST Create Product | POST   | 201             | ✅ OK     |
| PUT Update Product  | PUT    | 200             | ✅ OK     |
| DELETE Product      | DELETE | 200             | ✅ OK     |

Resultados
- Total de tests: 15
- Passed: 15
- Failed: 0
- Errors: 0

Evidencia
Las capturas de los resultados están en Captura 1.png y Captura 2.png

## Cómo importar la colección
1. Descargar el archivo .json de este repositorio
2. Abrir Postman → Import
3. Seleccionar el archivo descargado
4. Ejecutar con Collection Runner
