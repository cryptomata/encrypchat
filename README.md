# EncrypChat 🔐💬

**Mensajería Decentralizada y Privada en Monad Testnet**

EncrypChat es una aplicación de mensajería descentralizada construida sobre la red Monad Testnet que garantiza la privacidad total de las comunicaciones mediante criptografía end-to-end y tecnología blockchain.

## ¿Qué es EncrypChat?

EncrypChat revoluciona la mensajería privada al combinar:

- **🔒 Privacidad Absoluta**: Los mensajes se cifran localmente antes de ser enviados a la blockchain
- **🌐 Descentralización**: Sin servidores centrales, toda la comunicación se almacena de forma distribuida
- **⚡ Monad Testnet**: Aprovecha la velocidad y eficiencia de la red Monad
- **🔑 Control Total**: Solo tú y el destinatario pueden acceder a los mensajes
- **📱 Multiplataforma**: Disponible en iOS, Android y Web

## Características Principales

### Tecnología de Privacidad
- **Cifrado End-to-End**: Los mensajes se cifran antes de salir de tu dispositivo
- **Claves Privadas**: Tu wallet controla el acceso a tus conversaciones
- **Sin Metadatos**: La blockchain solo almacena datos cifrados

### Funcionalidades
- Mensajes privados entre wallets
- Historial de conversaciones descentralizado
- Notificaciones en tiempo real
- Interfaz intuitiva y moderna
- Soporte para múltiples dispositivos

## Tecnología

### Frontend (Esta App)
- **Expo React Native**: Aplicación multiplataforma
- **Wagmi + Viem**: Integración con blockchain Ethereum/Monad
- **Reown AppKit**: Conexión de wallets Web3
- **TypeScript**: Desarrollo type-safe

### Blockchain
- **Red**: Monad Testnet (Chain ID: 10143)
- **Smart Contracts**: Gestión de mensajes cifrados
- **Wallet Connect**: Compatibilidad con múltiples wallets

## Instalación y Desarrollo

### Prerrequisitos
- Node.js 18+
- Expo CLI
- Wallet compatible (MetaMask, etc.)
- Fondos en Monad Testnet para gas fees

### Configuración

1. **Instalar dependencias**
   ```bash
   npm install
   ```

2. **Iniciar servidor de desarrollo**
   ```bash
   npx expo start
   ```

3. **Ejecutar en plataforma específica**
   ```bash
   npm run android  # Android
   npm run ios      # iOS
   npm run web      # Web
   ```

### Desarrollo en la App

Puedes elegir ejecutar la app en:

- [Expo Go](https://expo.dev/go) - Para pruebas rápidas
- [Android Emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS Simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Desarrollo Web](http://localhost:8081)

### Scripts Disponibles

```bash
npm run lint          # Verificar calidad de código
npm run reset-project # Reiniciar estructura del proyecto
```

## Configuración Web3

### Wallet Setup
1. Instala MetaMask u otro wallet compatible
2. Agrega Monad Testnet a tu wallet:
   - **RPC**: https://testnet-rpc.monad.xyz
   - **Chain ID**: 10143
   - **Currency**: MON

### Obtener Testnet Tokens
Visita el faucet de Monad Testnet para obtener tokens MON necesarios para las transacciones.

## Arquitectura del Proyecto

```
app/
├── (tabs)/          # Navegación por pestañas
├── _layout.tsx      # Layout principal con providers Web3
components/          # Componentes reutilizables
constants/           # Constantes y configuración
hooks/              # Custom hooks de React
```

## Seguridad y Privacidad

⚠️ **Importante**: Esta aplicación maneja claves privadas y datos sensibles. Asegúrate de:

- Nunca compartir tu seed phrase o claves privadas
- Usar la app solo en dispositivos seguros
- Mantener tu wallet actualizado
- Hacer backup de tu wallet

## Roadmap

- [ ] **v1.0**: Mensajería básica cifrada
- [ ] **v1.1**: Grupos privados
- [ ] **v1.2**: Mensajes multimedia
- [ ] **v1.3**: Integración con otras redes
- [ ] **v2.0**: Llamadas de voz cifradas

## Contribuir

Este es un proyecto en desarrollo activo. Las contribuciones son bienvenidas:

1. Fork el proyecto
2. Crea tu feature branch
3. Commit tus cambios
4. Push al branch
5. Abre un Pull Request

## Licencia

Proyecto open source para demostrar el potencial de la mensajería descentralizada en Monad.

---

**🚀 Construido con amor para la comunidad Monad**
