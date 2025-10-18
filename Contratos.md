# Firmas BackEnd:

## GET paises

Curl:
```bash
curl --location '{dominio}/paises' \
--data ''
```

Response: 200
```json
[
  {
    "nombre": "Colombia",
    "id": 1
  },
  {
    "nombre": "Perú",
    "id": 2
  },
  {
    "nombre": "Ecuador",
    "id": 3
  },
  {
    "nombre": "México",
    "id": 4
  }
]
```

## GET proveedores

Curl:
```bash
curl --location '{dominio}/proveedores' \
--data ''
```

Response: 200
```json
[
    {
        "id": 1,
        "nombre": "James Rodriguez"
    },
    {
        "id": 2,
        "nombre": "Luis Diaz"
    },
    {
        "id": 3,
        "nombre": "David Ospina"
    },
    {
        "id": 4,
        "nombre": "JuanFer Quintero"
    }
]
```

## GET certificaciones

Curl:
```bash
curl --location '{dominio}/certificaciones' \
--data ''
```

Response: 200
```json
[
    {
        "codigo": "FDA",
        "id": 1,
        "nombre": "FDA (Food and Drug Administration)"
    },
    {
        "codigo": "EMA",
        "id": 2,
        "nombre": "EMA (European Medicines Agency)"
    },
    {
        "codigo": "INVIMA",
        "id": 3,
        "nombre": "INVIMA (Instituto Nacional de Vigilancia de Medicamentos y Alimentos)"
    },
    {
        "codigo": "DIGEMIT",
        "id": 4,
        "nombre": "DIGEMIT (Departamento de Investigación y Gestión de Medicamentos y Tecnologías Médicas)"
    },
    {
        "codigo": "COFEPRIS",
        "id": 5,
        "nombre": "COFEPRIS (Comisión Federal de Protección al Consumidor)"
    }
]
```

## GET categorias-suministros

Curl:
```bash
curl --location '{dominio}/categorias-suministros' \
--data ''
```

Response: 200
```json
[
    {
        "id": 1,
        "nombre": "Medicamentos especiales"
    },
    {
        "id": 2,
        "nombre": "Medicamentos controlados"
    },
    {
        "id": 3,
        "nombre": "Insumos quirurgicos y hospitalarios"
    },
    {
        "id": 4,
        "nombre": "Insumos reactivos"
    },
    {
        "id": 5,
        "nombre": "Pruebas diagnosticas"
    },
    {
        "id": 6,
        "nombre": "Equipos y dispositivos biomédicos"
    },
    {
        "id": 7,
        "nombre": "Otros (PPE, Materiales varios)"
    }
]
```

## POST vendedores

Curl:
```bash
curl --location --request POST '{dominio}/vendedores' \
--data '{
    "nombre": "JuanFer Quintero",
    "email": "juanfer@domain.com",
    "pais": 1,
    "estado": "ACTIVO"
}'
```

Response: 201
```json
{
    "id": 1,
    "nombre": "JuanFer Quintero",
    "email": "juanfer@domain.com",
    "pais": 1,
    "estado": "ACTIVO"
}
```


## POST proveedores

Curl:
```bash
curl --location --request POST '{dominio}/proveedores' \
--data '{
    "razon_social": "JuanFer Quintero",
    "paises_operacion": [1,2],
    "categorias_suministros": [1,2],
    "capacidad_cadena_frio": ["2-8°C", "-20°C"],
    "certificaciones": [1,2],
}'
```

Response: 201
```json
{
    "id": 1,
    "razon_social": "JuanFer Quintero",
    "paises_operacion": [1,2],
    "categorias_suministros": [1,2],
    "capacidad_cadena_frio": ["2-8°C", "-20°C"],
    "certificaciones": [1,2],
}
```

## POST producto con ficha tecnica URL

Curl:
```bash
curl --location --request POST '{dominio}/productos' \
--data '{
    "proveedor": 1,
    "nombre_producto": "Nombre del producto",
    "sku": "SKU del producto",
    "valor_unitario_usd": 123.12,
    "ficha_tecnica_url": "https://www.google.com",
    "condiciones": {
        "temperatura": "2-8°C",
        "humedad": "30-50%",
        "luz": "Protegido de la luz",
        "ventilacion": "Area ventilada",
        "seguridad": "Mantener fuera del alcance de niños",
        "envase": "Blíster"
    },
    "organizacion": {
        "tipo_medicamento": "Antibióticos",
        "fecha_vencimiento": "2026-12-31"
    },
    "valor_unitario": 4500,
    "certificaciones": [1, 3, 5],
    "tiempo_entrega_dias": 7
}'
```

Response: 201
```json
{
    "id": 1,
    "proveedor": 1,
    "nombre_producto": "Nombre del producto",
    "sku": "SKU del producto",
    "valor_unitario_usd": 123.12,
    "ficha_tecnica_url": "https://www.google.com",
    "condiciones": {
        "temperatura": "2-8°C",
        "humedad": "30-50%",
        "luz": "Protegido de la luz",
        "ventilacion": "Area ventilada",
        "seguridad": "Mantener fuera del alcance de niños",
        "envase": "Blíster"
    },
    "organizacion": {
        "tipo_medicamento": "Antibióticos",
        "fecha_vencimiento": "2026-12-31"
    },
    "valor_unitario": 4500,
    "certificaciones": [1, 3, 5],
    "tiempo_entrega_dias": 7
}
```

## POST producto con ficha tecnica PDF (multipart/form-data)

Curl:
```bash
curl --location --request POST '{dominio}/productos' \
  -H "Accept: application/json" \
  -F "proveedor=2" \
  -F "nombre_producto=Amoxicilina 500mg" \
  -F "sku=AMOX-500" \
  -F "valor_unitario_usd=1.23" \
  -F "ficha_tecnica_url=" \
  -F "ficha_tecnica_pdf=@/ruta/al/archivo/ficha.pdf;type=application/pdf" \
  -F "condiciones[temperatura]=2-8°C" \
  -F "condiciones[humedad]=30-50%" \
  -F "condiciones[luz]=Protegido de la luz" \
  -F "condiciones[ventilacion]=Area ventilada" \
  -F "condiciones[seguridad]=Mantener fuera del alcance de niños" \
  -F "condiciones[envase]=Blíster" \
  -F "organizacion[tipo_medicamento]=Antibióticos" \
  -F "organizacion[fecha_vencimiento]=2026-12-31" \
  -F "valor_unitario=4500" \
  -F "certificaciones[]=1" \
  -F "certificaciones[]=3" \
  -F "certificaciones[]=5" \
  -F "tiempo_entrega_dias=7"
```

Response: 201
```json
{
    "id": 1,
    "proveedor": 1,
    "nombre_producto": "Nombre del producto",
    "sku": "SKU del producto",
    "valor_unitario_usd": 123.12,
    "ficha_tecnica_url": "https://www.google.com",
    "condiciones": {
        "temperatura": "2-8°C",
        "humedad": "30-50%",
        "luz": "Protegido de la luz",
        "ventilacion": "Area ventilada",
        "seguridad": "Mantener fuera del alcance de niños",
        "envase": "Blíster"
    },
    "organizacion": {
        "tipo_medicamento": "Antibióticos",
        "fecha_vencimiento": "2026-12-31"
    },
    "valor_unitario": 4500,
    "certificaciones": [1, 3, 5],
    "tiempo_entrega_dias": 7
}
```
