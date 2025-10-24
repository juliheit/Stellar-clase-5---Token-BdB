# 🎧 Token BDB ✨ 🦈

Token desarrollado como parte del programa **Buen Día Builders** - Clase 5: Token Contract.

## 📋 Descripción

Este es un token ERC-20-like implementado en Rust usando Soroban SDK para la blockchain de Stellar. El token incluye todas las funcionalidades estándar según el CAP-46.

## ✨ Características

- ✅ Mint y Burn de tokens
- ✅ Transferencias entre cuentas
- ✅ Sistema de Allowances (approve/transfer_from)
- ✅ Metadatos configurables (name, symbol, decimals)
- ✅ Tests completos
- ✅ Deployado en Testnet

## 🛠️ Tecnologías

- **Rust** 1.90.0
- **Soroban SDK** 23.0.2
- **Stellar CLI** 23.1.4

## 📁 Estructura del Proyecto
```
token_bdb/
├── Cargo.toml          # Configuración y dependencias
└── src/
    ├── lib.rs          # Contrato principal
    ├── storage.rs      # Tipos de almacenamiento
    ├── errors.rs       # Manejo de errores
    └── test.rs         # Tests unitarios
```

## 🚀 Instalación y Uso

### Prerrequisitos

- Rust 1.74.0+
- Stellar CLI 23.0.0+
- WSL (si estás en Windows)

### Clonar y compilar
```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/token_bdb.git
cd token_bdb

# Compilar el contrato
stellar contract build
```

### Ejecutar tests
```bash
# Ejecutar todos los tests
cargo test

# O tests individuales
cargo test test_initialize
cargo test test_mint_and_balance
cargo test test_transfer
```

## 🧪 Tests Implementados

- ✅ `test_initialize` - Inicialización del token
- ✅ `test_mint_and_balance` - Minteo y consulta de balance
- ✅ `test_transfer` - Transferencias entre cuentas
- ✅ `test_initialize_empty_name_fails` - Validación de metadatos
- ✅ `test_initialize_empty_symbol_fails` - Validación de metadatos

## 🌐 Deploy en Testnet

El contrato está deployado en Stellar Testnet:

**Contract ID:** `CCN7OR2QAWZYXPNVRU35GMMA7HHYJF733V45NEMAIUJVEMJ5PW6RAGVK`

Puedes verificarlo en: [Stellar Expert](https://stellar.expert/explorer/testnet/contract/CCN7OR2QAWZYXPNVRU35GMMA7HHYJF733V45NEMAIUJVEMJ5PW6RAGVK)

### Funciones principales
```rust
// Inicializar el token
initialize(admin: Address, name: String, symbol: String, decimals: u32)

// Crear tokens (solo admin)
mint(to: Address, amount: i128)

// Quemar tokens
burn(from: Address, amount: i128)

// Transferir tokens
transfer(from: Address, to: Address, amount: i128)

// Aprobar gasto
approve(from: Address, spender: Address, amount: i128)

// Transferir en nombre de otro
transfer_from(spender: Address, from: Address, to: Address, amount: i128)

// Consultas
balance(account: Address) -> i128
allowance(from: Address, spender: Address) -> i128
name() -> String
symbol() -> String
decimals() -> u32
total_supply() -> i128
```

## 📚 Aprendizajes

Durante este proyecto aprendí:

- 💡 Desarrollo de smart contracts en Rust
- 💡 Implementación del estándar CAP-46
- 💡 Manejo de storage persistente vs instance
- 💡 Testing de contratos
- 💡 Deploy en blockchain real (testnet)
- 💡 Gestión de errores y validaciones

## 🐛 Troubleshooting

### Error: `can't find crate for core`
```bash
rustup target add wasm32v1-none
```

### Error: Version mismatch
Asegúrate de usar `soroban-sdk = "23.0.2"` en `Cargo.toml`

