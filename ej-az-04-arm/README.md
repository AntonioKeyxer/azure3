# ☁️ AZ-04 — Table Storage + Log Analytics Workspace con ARM

**Módulo:** 4 — Aprovisionamiento con IaC y Automatización  
**Herramienta:** Azure Resource Manager (ARM)  
**Tiempo estimado:** 20 minutos  
**Nivel:** Intermedio

---

## 🎯 Objetivo

Desplegar recursos de almacenamiento de datos y monitoreo en Azure utilizando una plantilla ARM en formato JSON. Al finalizar este ejercicio habrás creado:

- ✅ Una **Storage Account** con **Table Storage** y una tabla llamada `eventos`
- ✅ Un **Log Analytics Workspace** para centralizar logs y métricas

> ✅ Ninguno de estos recursos requiere cuota de VMs ni suscripción de pago. Los primeros 5 GB/mes de Log Analytics son gratuitos.

---

## 📋 Prerrequisitos

- Azure CLI instalado y autenticado (`az login`)
- Una suscripción de Azure activa con rol `Contributor`
- Resource Group ya creado (cada alumno debe usar su propio RG)

```bash
az account show
az account list --output table
```

---

## 📁 Archivos del Ejercicio

| Archivo | Descripción |
|---------|-------------|
| `azuredeploy.json` | Plantilla ARM principal |
| `azuredeploy.parameters.json` | Archivo de parámetros para el despliegue |

---

## 🏗️ Arquitectura Desplegada

```
Resource Group
├── Storage Account (Standard_LRS)
│     └── tableServices/default
│           └── tables/eventos
└── Log Analytics Workspace
      └── Retención: 30 días
      └── SKU: PerGB2018 (5 GB/mes gratis)
```

---

## 🔍 Conceptos ARM a Observar

### Recursos hijos con `dependsOn` explícito

En ARM, los recursos hijos se declaran con su tipo completo y nombre concatenado. Las dependencias deben declararse **manualmente** con `dependsOn`:

```json
{
  "type": "Microsoft.Storage/storageAccounts/tableServices",
  "name": "[concat(variables('storageAccountName'), '/default')]",
  "dependsOn": [
    "[resourceId('Microsoft.Storage/storageAccounts', variables('storageAccountName'))]"
  ]
}
```

```json
{
  "type": "Microsoft.Storage/storageAccounts/tableServices/tables",
  "name": "[concat(variables('storageAccountName'), '/default/eventos')]",
  "dependsOn": [
    "[resourceId('Microsoft.Storage/storageAccounts/tableServices', variables('storageAccountName'), 'default')]"
  ]
}
```

> 💡 Compara esto con Bicep (ej-az-03), donde la misma jerarquía se expresa con `parent` en dos líneas. En ARM necesitas construir el nombre completo con `concat()` y declarar cada dependencia con `resourceId()`.

### Validación de parámetros numéricos

ARM soporta `minValue` y `maxValue` directamente en la definición del parámetro:

```json
"logRetentionDays": {
  "type": "int",
  "defaultValue": 30,
  "minValue": 30,
  "maxValue": 90
}
```

---

## 🚀 Pasos del Ejercicio

### Paso 1 — Verificar el Resource Group

```bash
az group show --name <tu-resource-group>
```

### Paso 2 — Revisar la plantilla ARM

Abre `azuredeploy.json` y observa las secciones:

```json
{
  "contentVersion": "1.0.0.0",
  "parameters": { },
  "variables": { },
  "resources": [ ],
  "outputs": { }
}
```

Nota cómo los 4 recursos están en el mismo array plano, y las dependencias entre ellos se declaran con `dependsOn`.

### Paso 3 — Editar los parámetros

Abre `azuredeploy.parameters.json` y reemplaza `tu-nombre`:

```json
{
  "parameters": {
    "uniqueSuffix": {
      "value": "tu-nombre"
    }
  }
}
```

### Paso 4 — Validar la plantilla

```bash
az deployment group validate \
  --resource-group <tu-resource-group> \
  --template-file azuredeploy.json \
  --parameters @azuredeploy.parameters.json
```

### Paso 5 — Previsualizar cambios con what-if

```bash
az deployment group what-if \
  --resource-group <tu-resource-group> \
  --template-file azuredeploy.json \
  --parameters @azuredeploy.parameters.json
```

Analiza la salida:
- `+ Create` → Recurso nuevo
- `~ Modify` → Recurso que será modificado
- `- Delete` → Recurso que será eliminado

### Paso 6 — Desplegar la plantilla

```bash
az deployment group create \
  --name deploy-native-iac-04 \
  --resource-group <tu-resource-group> \
  --template-file azuredeploy.json \
  --parameters @azuredeploy.parameters.json
```

El despliegue tarda aproximadamente **2-3 minutos**.

### Paso 7 — Monitorear el despliegue

```bash
az deployment group show \
  --name deploy-native-iac-04 \
  --resource-group <tu-resource-group> \
  --query properties.provisioningState

az deployment operation group list \
  --name deploy-native-iac-04 \
  --resource-group <tu-resource-group> \
  --query '[*].{Recurso:properties.targetResource.resourceName,Estado:properties.provisioningState}' \
  --output table
```

### Paso 8 — Ver los Outputs

```bash
az deployment group show \
  --name deploy-native-iac-04 \
  --resource-group <tu-resource-group> \
  --query properties.outputs
```

Deberías ver algo como:

```json
{
  "storageAccountName":     { "value": "sttunombre<hash>" },
  "tableEndpoint":          { "value": "https://sttunombre<hash>.table.core.windows.net/" },
  "logWorkspaceName":       { "value": "log-tunombre-lab" },
  "logWorkspaceCustomerId": { "value": "<guid>" }
}
```

---

## ✅ Verificación

```bash
# Listar todos los recursos del Resource Group
az resource list \
  --resource-group <tu-resource-group> \
  --query '[*].{Nombre:name,Tipo:type,Estado:provisioningState}' \
  --output table

# Verificar la Storage Account
az storage account show \
  --resource-group <tu-resource-group> \
  --name <nombre-storage> \
  --query '{Nombre:name,SKU:sku.name,Estado:provisioningState}'

# Listar tablas creadas
az storage table list \
  --account-name <nombre-storage> \
  --auth-mode login \
  --output table

# Verificar el Log Analytics Workspace
az monitor log-analytics workspace show \
  --resource-group <tu-resource-group> \
  --workspace-name <nombre-workspace> \
  --query '{Nombre:name,SKU:sku.name,Retencion:retentionInDays,Estado:provisioningState}'
```

---

## 🧹 Limpieza

```bash
az deployment group delete \
  --name deploy-native-iac-04 \
  --resource-group <tu-resource-group>

echo "✅ Recursos eliminados, pero el Resource Group permanece"
```

---

## ARM vs Bicep — Comparativa de este ejercicio

| Aspecto | ARM (este ejercicio) | Bicep (ej-az-03) |
|---|---|---|
| Recursos hijos | `concat(nombre, '/default')` | `parent: storageAccount` |
| Dependencias | `dependsOn` explícito | Automático por referencia |
| Nombre del hijo | Nombre completo concatenado | Solo el segmento final |
| Validación numérica | `minValue` / `maxValue` en params | `@minValue` / `@maxValue` decoradores |
| Legibilidad | Más verboso | Más compacto |

---

## 🔍 Conceptos Clave Practicados

| Concepto | Descripción |
|----------|-------------|
| **Table Storage** | Almacén NoSQL de clave-valor dentro de una Storage Account |
| **Recursos hijos en ARM** | Se declaran con tipo y nombre completo usando `concat()` |
| **dependsOn** | Dependencia explícita requerida en ARM para recursos hijos |
| **resourceId()** | Función ARM para construir el ID de un recurso y usarlo en dependencias |
| **Log Analytics Workspace** | Servicio centralizado de logs y métricas en Azure Monitor |
| **PerGB2018** | SKU de Log Analytics con primeros 5 GB/mes gratuitos |
| **reference()** | Función ARM para leer propiedades de un recurso desplegado en outputs |

---

## 💡 Retos Opcionales

1. Agrega una segunda tabla llamada `usuarios` al mismo tableService.
2. Cambia `logRetentionDays` a `90` y observa el `what-if`.
3. Compara el JSON de este ejercicio con el Bicep del ej-az-03. ¿Cuántas líneas ahorra Bicep?

---

## 📚 Referencias

- [Recursos secundarios en ARM](https://learn.microsoft.com/es-es/azure/azure-resource-manager/templates/child-resource-name-type)
- [ARM resource: Storage Tables](https://learn.microsoft.com/es-es/azure/templates/microsoft.storage/storageaccounts/tableservices/tables)
- [ARM resource: Log Analytics Workspace](https://learn.microsoft.com/es-es/azure/templates/microsoft.operationalinsights/workspaces)
- [Función resourceId()](https://learn.microsoft.com/es-es/azure/azure-resource-manager/templates/template-functions-resource#resourceid)
- [Función reference()](https://learn.microsoft.com/es-es/azure/azure-resource-manager/templates/template-functions-resource#reference)
