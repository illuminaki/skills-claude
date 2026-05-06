---
name: generar-tests
description: Genera tests unitarios para el codigo indicado. Usa cuando el usuario pida escribir tests, crear pruebas unitarias, cubrir una funcion con tests, o diga "testea esto" o "agrega tests".
---

Para generar tests del codigo indicado sigue estos pasos:

1. Lee el codigo que se va a testear completamente
2. Identifica: las entradas posibles, los outputs esperados, los casos borde y los errores que puede lanzar
3. Revisa si hay un archivo de tests existente para seguir el mismo patron y framework

## Casos que debes cubrir siempre

- Caso feliz: la funcion funciona con inputs validos tipicos
- Inputs invalidos: null, undefined, strings vacios, numeros negativos segun corresponda
- Casos borde: el valor minimo y maximo aceptable, listas vacias, strings muy largos
- Errores esperados: verifica que la funcion lanza o retorna el error correcto cuando debe

## Reglas de escritura

- Cada test tiene un nombre que describe exactamente que verifica: `debe retornar null cuando el usuario no existe`
- Un test verifica una sola cosa. Si necesitas verificar dos comportamientos, son dos tests
- No uses logica condicional dentro de los tests (if, loops). Si necesitas iterar casos, usa test parametrizado
- Los mocks se usan solo para dependencias externas (base de datos, APIs, sistema de archivos). No mockees la logica que estas probando
- Usa los mismos imports y convenciones del archivo de tests existente si lo hay

## Formato de entrega

Primero lista los casos que vas a cubrir y por que. Luego escribe el codigo de los tests. Si hay casos que no puedes cubrir sin mas contexto, mencionalos al final.
