# ⚽ MUNDIAL 2026 - Juego de Apuestas Deportivas en Solana

Una aplicación web completa para apuestas deportivas del Mundial de Fútbol 2026 integrada con blockchain Solana. Gestiona tu saldo, participa en quinielas, predice brackets y realiza apuestas en partidos en vivo.

## 🎮 Características

- **💰 Cartera Solana**: Conecta Phantom Wallet para realizar apuestas reales
- **🎰 Quiniela Interactiva**: Predice el campeón del mundial
- **🏆 Sistema de Bracket**: Construye tu pronóstico match por match
- **📊 Apuestas en Vivo**: Apuesta en partidos con odds dinámicas
- **📱 Responsive Design**: Optimizado para desktop y móvil
- **🔐 Almacenamiento Local**: Los datos se guardan en localStorage
- **🎨 Tema Cyberpunk**: Interfaz moderna con estética Solana
- **🔊 Efectos de Audio**: Sonidos interactivos (desactivables)

## 🚀 Inicio Rápido

1. **Clona el repositorio o descarga el archivo**:
```bash
git clone https://github.com/tu-usuario/mundial-2026.git
cd mundial-2026
```

2. **Abre en tu navegador**:
- Opción simple: Abre directamente `Mundial2026_FUSION_FINAL_GITHUB_READY.html` en tu navegador
- Opción servidor local: 
```bash
python -m http.server 8000
# Luego visita http://localhost:8000
```

3. **Conecta tu wallet (opcional)**:
- Instala [Phantom Wallet](https://phantom.app)
- Haz clic en "Conectar Wallet" 
- Autoriza la conexión

## 📊 Estructura de la Aplicación

```
├── Dashboard          → Resumen de saldo y últimas transacciones
├── Quiniela          → Predicción de campeón mundial
├── Bracket           → Sistema de predicciones por ronda
├── Apuestas          → Participa en apuestas de partidos
├── Historial         → Registro de todas tus acciones
└── Ajustes           → Configuración y descarga de datos
```

## 💾 Almacenamiento de Datos

Los datos se guardan automáticamente en `localStorage` del navegador:
- **mundial2026_appState**: Estado de la aplicación
- **mundial2026_quiniela**: Datos de quiniela
- **mundial2026_bracket**: Datos del bracket

**Importar datos**: Usa el botón en Ajustes para descargar un backup JSON

## 🔌 Integración Solana

### Requisitos:
- Phantom Wallet instalado ([descargar](https://phantom.app))
- Conexión a Internet
- Red Solana activa

### Métodos Disponibles:
```javascript
conectarWallet()        // Conecta Phantom Wallet
appState.walletAddress  // Obtén dirección conectada
appState.saldo         // Saldo actual en SOL
```

## 🛠️ Tecnologías

- **HTML5**: Estructura semántica
- **CSS3**: Grid, Flexbox, Animaciones
- **JavaScript Vanilla**: Sin dependencias externas
- **Chart.js**: Gráficos (opcional)
- **Solana Web3.js**: Integración blockchain
- **LocalStorage API**: Persistencia de datos

## 📱 Responsive Breakpoints

- Desktop: 1400px max-width
- Tablet: Columnas adaptativas
- Mobile: Stack vertical, inputs optimizados

## 🎨 Paleta de Colores

```css
--primary: #00aa44      (Verde)
--secondary: #ffd700    (Oro)
--solana: #14f195       (Verde Solana)
--accent: #ff00ff       (Magenta)
--dark: #0a0e27         (Gris oscuro)
--darker: #050813       (Negro)
```

## 🔐 Seguridad

- ✅ Sin servidor central - datos locales
- ✅ Validación de inputs
- ✅ Escape de caracteres especiales en eventos
- ✅ Confirmación de acciones destructivas
- ✅ Tokens securos con Phantom

## 🐛 Troubleshooting

### Phantom no se detecta
- Asegúrate de estar en una pestaña normal (no incógnito)
- Recarga la página después de instalar Phantom
- Comprueba que Phantom está habilitado en Extensiones

### Los datos no se guardan
- Verifica que localStorage no esté deshabilitado
- Vacía la caché si los datos se ven corruptos
- Usa el botón "Descargar datos" en Ajustes para hacer backup

### Apuestas no funcionan
- Conecta tu wallet primero
- Asegúrate de tener suficiente saldo
- Monto mínimo: 0.1 SOL

## 📝 Licencia

MIT - Libre para uso personal y comercial

## 👤 Autor

**BIO-NEXUS 67** (Eduardo Fuentes)
- 🌍 Salina Cruz, Oaxaca, México
- 🔗 GitHub: [@demitry001-sketch](https://github.com/demitry001-sketch)
- 📱 Comunidad: [Gamers Salina Cruz, Oaxaca](https://facebook.com/gamerssalinacruz)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios mayores, por favor abre un issue primero.

## 📞 Soporte

Si encuentras bugs o tienes sugerencias:
1. Abre un **Issue** en GitHub
2. Describe el problema detalladamente
3. Incluye pasos para reproducir

## ⚡ Roadmap v2

- [ ] Integración con datos de mercado en vivo (CoinGecko API)
- [ ] Sistema de logros y badges
- [ ] Competencia multijugador
- [ ] Gráficos de rendimiento mejorados
- [ ] Dark/Light mode toggle
- [ ] PWA (Progressive Web App)
- [ ] Soporte múltiples idiomas

## 🙏 Agradecimientos

- Solana Foundation por la blockchain
- Phantom Wallet por la integración
- Chart.js por gráficos
- CDN de Cloudflare

---

**⚠️ Aviso Legal**: Esta es una aplicación educativa y de demostración. Úsala responsablemente. No nos hacemos responsables de pérdidas.

---

**Versión**: 1.0.0 BETA  
**Última actualización**: Junio 2026  
**Estado**: Activo y en desarrollo
