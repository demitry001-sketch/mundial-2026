# Changelog - MUNDIAL 2026

Todos los cambios significativos en este proyecto se documentan en este archivo.

## [1.0.0] - 2026-06-07

### ✨ Mejoras Principales (Versión GitHub Ready)

#### 🔧 Optimizaciones de Código
- ✅ Refactorizado almacenamiento local para mejor persistencia
- ✅ Validaciones más robustas en inputs de apuestas
- ✅ Mejorada seguridad contra inyección de caracteres especiales
- ✅ Optimización de funciones repetidas
- ✅ Mejor manejo de errores en conectores de wallet

#### 🎨 Mejoras UI/UX
- ✅ Animaciones suavizadas (fadeIn, popIn)
- ✅ Mejor contraste y legibilidad de colores
- ✅ Responsive design mejorado para móviles
- ✅ Hovers más fluidos en botones y cards
- ✅ Modal de alerta personalizado reemplazando alert() nativo
- ✅ Mejor organización visual de secciones
- ✅ Iconos emoji coherentes en toda la interfaz

#### 🔐 Seguridad
- ✅ Validación de montos de apuesta
- ✅ Confirmación antes de acciones destructivas
- ✅ Escape de strings en eventos onclick
- ✅ Validación de máxima longitud en inputs numéricos
- ✅ Protección contra localStorage corrupto

#### 📱 Responsive & Accesibilidad
- ✅ Breakpoints optimizados para tablet y móvil
- ✅ Soporte para `prefers-reduced-motion`
- ✅ Textos alternativos para funciones de audio
- ✅ Mejor tamaño de touch targets en móvil
- ✅ Overflow controlado en container del bracket

#### 🎵 Audio & Feedback
- ✅ Sonidos generados por Web Audio API (sin archivos externos)
- ✅ Toggle para habilitar/deshabilitar sonidos
- ✅ Feedback visual mejorado en selecciones

#### 📊 Nuevas Funcionalidades
- ✅ Sistema completo de historial de actividad
- ✅ Descarga de datos en JSON para backup
- ✅ Contador de apuestas activas en dashboard
- ✅ Mejor visualización de últimas transacciones
- ✅ Información beta visible en ajustes

#### 🧹 Limpieza & Mantenimiento
- ✅ Documentación mejorada inline
- ✅ Organización de secciones con comentarios claros
- ✅ Nombres de variables descriptivos
- ✅ Funciones agrupadas lógicamente
- ✅ Eliminado código muerto y comentarios obsoletos

#### 📝 Documentación
- ✅ README.md completo
- ✅ Instrucciones de inicio rápido
- ✅ Troubleshooting guide
- ✅ Paleta de colores documentada
- ✅ Estructura de datos explicada
- ✅ Roadmap para v2

### 🐛 Bugs Corregidos
- ✅ Modal de alerta que no se cerraba automáticamente
- ✅ Campos de input sin máxima longitud
- ✅ Caracteres especiales causando errores en onclick
- ✅ localStorage sin validación de JSON corrupto
- ✅ Transacciones sin timestamp consistente

### 🚀 Performance
- ✅ Más fluido auto-save cada 10 segundos
- ✅ Renderizado optimizado de historial
- ✅ LocalStorage más eficiente
- ✅ Eventos delegados donde sea posible

### 📋 Notas de Desarrollo
- Archivo único HTML (no requiere build)
- Sin dependencias externas (CDN seguro para Chart.js)
- Compatible con navegadores modernos (Chrome, Firefox, Safari, Edge)
- Testeado en desktop y mobile

---

## [0.9.0] - Versión Beta Anterior

Versión anterior con funcionalidades básicas:
- Interfaz inicial
- Sistema de quiniela
- Bracket predicción
- Apuestas básicas
- Integración Phantom Wallet preliminar

---

## Formato de Versionado

Seguimos [Semantic Versioning](https://semver.org/):
- **MAJOR**: Cambios incompatibles
- **MINOR**: Nuevas funcionalidades compatibles
- **PATCH**: Correcciones de bugs

## 🔮 Próximas Versiones

### [1.1.0] (Planeado)
- [ ] Integración datos en vivo Firecrawl (SOL, BTC, ETH)
- [ ] Dark mode toggle completo
- [ ] Más partidos y opciones de apuesta
- [ ] Tabla de leaderboard local
- [ ] Exportar a CSV adicional

### [2.0.0] (Futuro)
- [ ] PWA (Progressive Web App)
- [ ] Backend Node.js para datos persistentes
- [ ] Base de datos MongoDB
- [ ] API REST
- [ ] Multiidioma (ES, EN, PT)
- [ ] Integración Devnet Solana
- [ ] Sistema de rewards real
- [ ] Chat en vivo para usuarios

---

## Cómo Actualizar

```bash
# Descarga la última versión
git pull origin main

# O descarga el archivo directamente desde GitHub
```

## Compatibilidad

| Navegador | Versión Mínima |
|-----------|----------------|
| Chrome    | 90+            |
| Firefox   | 88+            |
| Safari    | 14+            |
| Edge      | 90+            |

## 🙌 Créditos

Desarrollado por **BIO-NEXUS 67** (Eduardo Fuentes)  
Actualización principal: Junio 2026

---

Para reportar bugs o sugerir mejoras: [Abre un Issue](https://github.com/tu-repo/issues)
